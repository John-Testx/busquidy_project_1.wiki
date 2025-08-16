Welcome to the busquidy_project_1 wiki!

# Pasos de instalacion:

* abrir 1 terminal:

* * cd ./plataforma/app/

*Dependencias para front (React / Vite) cd ./busquidy/

* * npm install @fortawesome/fontawesome-free
* * npm install bootstrap
* * npm install react-router-dom
* * npm install react-select
* * npm install react-icons
* * npm install bootstrap-icons
* * npm install react-modal
* * npm install jwt-decode
* * npm install axios
* * npm install lucide-react
* * npm install react-toastify
* * npm install recharts
* * npm install --save-dev vite @vitejs/plugin-react

* Dependencias para backend (Node / Express) cd ./busquidy/backend/

* * npm install dotenv
* * npm install express
* * npm install body-parser
* * npm install mysql
* * npm install cors
* * npm install express-session
* * npm install jsonwebtoken
* * npm install bcryptjs
* * npm install crypto-browserify
* * npm install multer
* * npm install pdf-parse
* * npm install mammoth
* * npm install compromise
* * npm install mysql2
* * npm install transbank-sdk

DevDependencies (solo para desarrollo, también para backend)

npm install --save-dev nodemon

# Pasos en terminal
* Abrir 2 terminales distintas
* La 1era terminal para conectarse a la bd

* cd ./busquidy/backend/

* node server.js  (tiene que mostrarse un mensaje que diga que la conexion fue un exito)
* npx nodemon server.js

* y en el primer terminal:

* npm run dev y en unos varios segundos (igual se tarda su casi minuto), se abre la pagina web

* Si manda algun tipo de error debe de ser que te falta instalar algo, ya sea un modulo y si es asi ve que dice el codigo,
* por ejemplo te dira error module cors verifica con un chat por que da ese error y ahi te mencionará que te falta.