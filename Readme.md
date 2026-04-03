Halo ini test

1. Install json-server (if not already installed):


npm install -g json-server
2. Run the database:


json-server --watch db.json
or with a custom port:


json-server --watch db.json --port 3001
3. Access your API:

Once running, your endpoints will be available at:

http://localhost:3000/biodata — GET all biodata
http://localhost:3000/biodata/1 — GET by ID
Supports GET, POST, PUT, PATCH, DELETE out of the box