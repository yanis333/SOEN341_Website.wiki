For the backend, each function contains their own backend. Whenever the page needs access to the database, a file is created and is only used for that function. This means, usually from backend file to backend file, there is no connections. Exceptional cases are when we need to keep track of the user id or username to make another backend file between each other.

This is an image of the frontend architecture and how the pages are linked.


![](https://github.com/yanis333/SOEN341_Website/blob/travisTesting/Img/architecture.png)

