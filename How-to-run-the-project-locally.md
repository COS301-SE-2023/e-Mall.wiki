# Prerequisites

Before running the project, make sure you have the following prerequisites installed:

- Docker: [Download and Install Docker](https://www.docker.com/products/docker-desktop/)

- Env files: [Please email for files](mailto:syntax.sharks@gmail.com)

# Installation

Follow these steps to set up the project:

1. Clone the repository:

   ```bash
   git clone https://github.com/COS301-SE-2023/e-Mall.git

2. Open your code editor of choice and open a terminal 

3. Add the appropriate env files in their appropriate directory

<pre>
.
├── .github
├── api
│   ├── api
|       ├── .env
│       └── .env.prod
├── app
│   ├── src
|       ├── environments
|           ├── env.ts
│           └── env.prod.ts
</pre>


3. Change the project directory
    ```bash
   cd app

4. Start the application
   ```bash
   yarn start

5. Open your browser 
- APP: 
   ```bash
   localhost:4200
- API:    
   ```bash
   localhost:3000/admin