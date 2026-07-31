

<!-- PROJECT LOGO -->
<br />
<!--  <div style="display: flex;justify-content: center;">  -->
<!--   <img horizontal-align="center" src="https://res.cloudinary.com/de5awe7fs/image/upload/v1624365218/Divine/photo_2021-06-22_14-44-20.jpg" style="width: 10px;"/> -->
<!--  </div> -->
  <h3 align="center">Bot Divine Burger</h3>


<!-- ABOUT THE PROJECT -->
## Acerca del Proyecto

Divine-burger-bot es un bot de Telegram para entrega de comida en línea, creado para un restaurante de comida rápida llamado Divine Burger.

Características principales:
* Navegar por el menú 
* Agregar artículos al carrito 
* Realizar pedidos a cualquier ubicación o para consumir en el local
* Recibir notificaciones sobre descuentos y concursos


### Tecnologías Utilizadas

* [NodeJS](https://nodejs.org/) 
* [Mongodb](https://www.mongodb.com/) + [Mongoose](https://mongoosejs.com/)
* [node-telegram-bot-api](https://www.npmjs.com/package/node-telegram-bot-api)



<!-- GETTING STARTED -->
## Cómo Empezar

La configuración de este proyecto es fácil y directa

### Instalación

1. Obtén una clave API gratuita en [https://t.me/botfather)
2. Clona el repositorio
   ```sh
   git clone https://github.com/abrehamgezahegn/divine-burger-bot.git
   ```
3. Instala los paquetes de NPM
   ```sh
   npm install
   ```
4. Ingresa tus claves en `.env`
   ```JS
    BOT_TOKEN= [YOUR_TELEGRAM_BOT_KEY]
    TELEGRAM_GROUP_ID=[YOUR_TELEGRAM_GROUP_ID] # grupo de telegram para recibir pedidos
    DATABASE_URL=[YOUR_MONGODB_DATABASE_URL]
    HEROKU_URL=[HEORKU_ENDPOINT] # para despliegue en heroku
   ```

# Vista general del repositorio
    Estructura
         ├──src  
            ├── controllers
            |   ├── cart
            |   ├── home
            |   ├── order
            ├── events	
            │   ├── load_models.py (descarga modelos desde Drive)
            │   ├── predict.py
            ├── schemas
            ├── staticData
            ├── utils
            ├── index.js


<!-- CONTRIBUTING -->
## Contribuir

Las contribuciones son lo que hacen de la comunidad de código abierto un lugar increíble para aprender, inspirarse y crear. Cualquier contribución que realices es **muy apreciada**.

1. Haz un Fork del Proyecto
2. Crea tu rama de características (`git checkout -b feature/AmazingFeature`)
3. Confirma tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Sube a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request




<!-- CONTACT -->
## Contacto

Abreham Gezahegn - abreham0913@email.com

Enlace del Proyecto: [@divineburger_bot ](https://t.me/divineburger_bot)




<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[contributors-shield]: https://img.shields.io/github/contributors/othneildrew/Best-README-Template.svg?style=for-the-badge
[contributors-url]: https://github.com/othneildrew/Best-README-Template/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/othneildrew/Best-README-Template.svg?style=for-the-badge
[forks-url]: https://github.com/othneildrew/Best-README-Template/network/members
[stars-shield]: https://img.shields.io/github/stars/othneildrew/Best-README-Template.svg?style=for-the-badge
[stars-url]: https://github.com/othneildrew/Best-README-Template/stargazers
[issues-shield]: https://img.shields.io/github/issues/othneildrew/Best-README-Template.svg?style=for-the-badge
[issues-url]: https://github.com/othneildrew/Best-README-Template/issues
[license-shield]: https://img.shields.io/github/license/othneildrew/Best-README-Template.svg?style=for-the-badge
[license-url]: https://github.com/othneildrew/Best-README-Template/blob/master/LICENSE.txt
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://linkedin.com/in/othneildrew
[product-screenshot]: images/screenshot.png
