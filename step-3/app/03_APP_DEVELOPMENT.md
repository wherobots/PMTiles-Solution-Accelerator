### File 4: Step 3 Documentation (`03_APP_DEVELOPMENT.md`)

```markdown
# Step 3: Application Development

In this final step, you will build a lightweight frontend application to visualize the data. We use **MapLibre GL JS** because it supports 3D extrusion and vector tiles natively.

## Setup
1. Create a new folder on your computer named `app`.
2. Inside that folder, create a file named `index.html`.

## The Code
Use the code in the file `index.html`.


## Running the App
Because modern browsers enforce security policies (CORS), you cannot simply double-click the HTML file. You must run a local server.

1. Open your terminal/command prompt.
2 .Navigate to your app folder.
3. Run the following command:

```bash
python3 -m http.server
```

4. Open your web browser and go to: http://localhost:8000.