Full-Stack Integration Analysis
___________________________________________________________________________________________________
1. CORS Explained
CORS stands for Cross-Origin Resource Sharing. It is a safety rule in the browser. A website can only get data from another website if that other website says "yes, you are allowed."

In a MERN app, the React client runs at http://localhost:3000 and the Express server runs at http://localhost:5000. The port numbers are different, so the browser sees them as two different origins. When React asks the server for data, the server does not say "you are allowed." The browser then blocks the answer and shows a CORS error. The server did get the request. The browser just will not give the answer to React.

Two ways to fix this while developing:

Use a proxy. Add "proxy": "http://localhost:5000" in the React package.json (in Vite, use server.proxy). React sends the request to its own dev server, which passes it on to Express. The browser sees only one origin, so there is no error. This only works in development, not in production.
Use the cors package in Express. Install it and write app.use(cors({ origin: "http://localhost:3000" })). The server now tells the browser that the client is allowed. This also works in production, but you must allow only the origins you trust.

_________________________________________________________________________________________________
2. Environment Management
Writing the API URL directly in React code, like http://localhost:5000/api, is a bad idea for these reasons:

The URL is different in development and production. You would have to edit the code every time you deploy.
It is easy to forget to change it, and then the app breaks.
The URL is saved in Git for everyone to see.
Environment variables fix this. We keep settings in a .env file, outside the code.

On the client: put REACT_APP_API_URL=http://localhost:5000 in .env (Vite uses VITE_API_URL). In code, use process.env.REACT_APP_API_URL. Each environment has its own value. Remember that anyone can see these values in the browser, so never put secrets here.

On the server: the dotenv package reads the .env file and puts the values into process.env. Private things go here, such as MONGO_URI, JWT_SECRET and PORT. We add .env to .gitignore so passwords are never uploaded to GitHub.
_________________________________________________________________________________________________
3. Data Fetching Trade-offs
A big advantage of axios over fetch is that it saves work in a large app. With axios you can set the base URL once using axios.create({ baseURL }). You can also use interceptors. An interceptor is code that runs on every request or response. For example, it can add the login token to every request, or send the user to the login page when the server replies with 401.

Axios also turns the response into JSON for you. It also treats error statuses like 404 and 500 as real errors, so they go to catch. With fetch, you must check response.ok and call .json() yourself every time, and fetch only throws an error when the network fails. For a big project, axios means less repeated code and fewer mistakes. The only cost is one extra package to install.

