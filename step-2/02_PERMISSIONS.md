# Step 2: AWS S3 Configuration

If you wish to host the generated PMTiles file yourself, you must configure an AWS S3 bucket. If you skip this step, you can use the public URL provided in Step 3.

## 1. Create the Bucket
1. Go to the AWS Console > S3.
2. Create a new bucket (e.g., `commercial-iq-tiles`).
3. Uncheck "Block all public access" if you intend to make the file public.

## 2. CORS Configuration (Critical)
For a browser-based map (Step 3) to load tiles from your S3 bucket, you must enable Cross-Origin Resource Sharing (CORS).

1. Open your Bucket > Permissions Tab.
2. Scroll to **Cross-origin resource sharing (CORS)**.
3. Paste the following configuration:

```json
[
    {
        "AllowedHeaders": [
            "*"
        ],
        "AllowedMethods": [
            "GET",
            "HEAD"
        ],
        "AllowedOrigins": [
            "*"
        ],
        "ExposeHeaders": [],
        "MaxAgeSeconds": 3000
    }
]
```

_Note: In production, replace "AllowedOrigins": ["*"] with your specific domain (e.g., ["https://myapp.com"])._

## 3. IAM Permissions for Wherobots

To allow the Wherobots Notebook to write the file directly to S3, your Wherobots instance needs permissions.
Create an IAM User (or Role) with the following policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::your-bucket-name",
                "arn:aws:s3:::your-bucket-name/*"
            ]
        }
    ]
}
```

Add the AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY to your Wherobots Environment Variables (or pass them via Spark configuration).