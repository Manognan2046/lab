# Lab File Browser

A small Next.js app that presents lab source files in a JupyterLab-style file browser and serves the source as plain text to `curl` requests.

## Screenshots

### Ubuntu workflow (`wp` branch)

These screenshots show the Ubuntu terminal workflow and a source file opened in the browser on the `wp` branch.

![Ubuntu terminal: lab directories](terminal1.png)

![Ubuntu terminal: source directory](terminal2.png)

![Source file displayed in the browser](file.png)

### JupyterLab-style browser (`main` branch)

![JupyterLab-style file browser](Jupyter.png)

## Run locally

Requirements: Node.js and npm.

```bash
npm install
npm run dev
```

Open <http://localhost:3000> in a browser. Keep the development server running while making requests in a second terminal.

## Verify the curl endpoints

On `main`, the available lab key is `cv`. The following steps use the current `main` data and show the directory-to-file flow.

1. List the lab keys available at the root:

   ```bash
   curl --fail --show-error http://localhost:3000/
   ```

   Expected output:

   ```text
   cv
   ```

2. List the folders in the `cv` lab:

   ```bash
   curl --fail --show-error http://localhost:3000/cv
   ```

   Expected output:

   ```text
   CV
   ```

3. List files in the `CV` folder:

   ```bash
   curl --fail --show-error http://localhost:3000/cv/CV
   ```

   This returns the available source filenames, including `Q1_Filters_and_Edges.py`.

4. Fetch a source file as plain text:

   ```bash
   curl --fail --show-error http://localhost:3000/cv/CV/Q1_Filters_and_Edges.py
   ```

   To save it instead of printing it in the terminal:

   ```bash
   curl --fail --show-error \
     http://localhost:3000/cv/CV/Q1_Filters_and_Edges.py \
     --output Q1_Filters_and_Edges.py
   ```

The middleware detects curl's user agent and returns plain-text directory listings. File requests are served as `text/plain`; `--fail` makes curl exit with an error for unsuccessful HTTP responses.

The Ubuntu screenshots show `cd` and `cn` paths from `wp`; those are not the lab keys in the `main` data shown above. To discover the keys on whichever branch is checked out, start the app and request `/` first, then use a key returned by that request in the next URL.