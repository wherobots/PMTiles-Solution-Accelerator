# Step 1: Data Processing with Wherobots

In this step, you will run a single consolidated Jupyter Notebook that handles the entire ETL (Extract, Transform, Load) pipeline.

## The Logic Flow

The notebook performs the following operations:
1. **Scope Definition**: Defines a Bounding Box (WKT) for Downtown Seattle to limit query costs.
2. **Ingest**: Loads Building polygons and Retail Points from the Wherobots Catalog, filtering immediately using `ST_Intersects` (Predicate Pushdown).
3. **Spatial Join**: Links Points to Polygons to determine which tenants occupy which building.
4. **Aggregation**: Calculates metrics (Tenant Count, Brand Lists) per building.
5. **Export**: Converts the resulting DataFrame into a PMTiles archive.

## Running the Notebook

1. Log in to your Wherobots Cloud Console.
2. Create a new Notebook instance (Runtime: Medium recommended).
3. Copy the code below into a single cell or import the provided `.ipynb` file.
4. Execute the cells.

### Consolidated Notebook Code

```python
from sedona.spark import *
from pyspark.sql import functions as F
from wherobots.vtiles import generate_pmtiles

# 1. Initialize Context
config = SedonaContext.builder().getOrCreate()
sedona = SedonaContext.create(config)

# 2. Define Scope (Downtown Seattle)
SEATTLE_BBOX = "POLYGON((-122.355 47.600, -122.325 47.600, -122.325 47.620, -122.355 47.620, -122.355 47.600))"

# 3. Load & Filter Data
# Buildings
buildings_df = sedona.sql(f"""
    SELECT id as building_id, height, names.primary as building_name, geometry as b_geom
    FROM wherobots_open_data.overture_maps_foundation.buildings_building
    WHERE ST_Intersects(geometry, ST_GeomFromWKT('{SEATTLE_BBOX}'))
""")

# Retail POIs
pois_df = sedona.sql(f"""
    SELECT fsq_place_id, name as store_name, geometry as p_geom
    FROM wherobots_open_data.foursquare.places
    WHERE ST_Intersects(geometry, ST_GeomFromWKT('{SEATTLE_BBOX}'))
    AND (array_contains(fsq_category_labels, 'Retail') OR array_contains(fsq_category_labels, 'Dining and Drinking'))
""")

# 4. Spatial Join (Tenants -> Buildings)
buildings_df.createOrReplaceTempView("buildings")
pois_df.createOrReplaceTempView("pois")

joined_df = sedona.sql("""
    SELECT b.building_id, b.height, b.b_geom, p.store_name
    FROM buildings b
    LEFT JOIN pois p ON ST_Intersects(b.b_geom, p.p_geom)
""")

# 5. Aggregate Metrics
metrics_df = joined_df.groupBy("building_id", "height", "b_geom") \
    .agg(F.count("store_name").alias("tenant_count"), 
         F.concat_ws(", ", F.collect_set("store_name")).alias("tenant_list")) \
    .withColumnRenamed("b_geom", "geometry")

# 6. Generate PMTiles
# NOTE: If you have S3 setup (Step 2), change this path to your S3 bucket (e.g., "s3a://my-bucket/output.pmtiles")
# Otherwise, save locally to the notebook environment.
output_path = "seattle_commercial_iq.pmtiles"
generate_pmtiles(metrics_df, output_path=output_path, layer_name="buildings", min_zoom=10, max_zoom=16)

print(f"✅ Processing Complete. Artifact generated at {output_path}")