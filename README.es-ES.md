

# Ohio Covid 19 Toolkit

**ACTUALIZACIÓN 5/14/2020:** [https://secure.jfs.ohio.gov/covid-19-fraud/](https://secure.jfs.ohio.gov/covid-19-fraud/) ¡está caído!

Los administradores del sitio actualizaron el formulario para agregar un recaptcha.

Para sortear esto, necesitarás [crear una cuenta de 2Captcha y comprar créditos](https://2captcha.com/).

Donde comenzó todo: [https://pastebin.com/xPg08H7C](https://pastebin.com/xPg08H7C).

## Requisitos

- node 12+
- yarn

## Configuración

Instalar Node y Yarn

```bash
curl -sL https://deb.nodesource.com/setup_13.x | sudo -E bash -
sudo apt-get install -y nodejs


curl -sL https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt-get update && sudo apt-get install -y yarn
```

Dependencias para el comando de instalación de puppeteer:

```bash
apt-get install -y ca-certificates fonts-liberation gconf-service libappindicator1 libasound2 libatk1.0-0 libatk-bridge2.0-0 libc6 libcairo2 libcups2 libdbus-1-3 libexpat1 libfontconfig1 libgbm1 libgcc1 libgconf-2-4 libgdk-pixbuf2.0-0 libglib2.0-0 libgtk-3-0 libnspr4 libnss3 libpango-1.0-0 libpangocairo-1.0-0 libstdc++6 libx11-6 libx11-xcb1 libxcb1 libxcomposite1 libxcursor1 libxdamage1 libxext6 libxfixes3 libxi6 libxrandr2 libxrender1 libxss1 libxtst6 lsb-release wget xdg-utils libgbm1
```

## Instalación

Finalmente, puedes instalar la CLI en sí:

```bash

yarn global add ohio-covid-toolkit

```

## Uso

Ahora, puedes ejecutar el script.

Proporciona tu clave de 2Captcha como argumento obligatorio de línea de comandos

```bash

ohio-covid-toolkit ddcbf7e89c77e.....

```

puedes presionar `ctrl + c` o `cmd + c` para salir en cualquier momento

## Ejemplo avanzado de uso con screen

Si lo usas con `screen`, puedes ejecutar y gestionar múltiples instancias a la vez

Crear usuario:

```bash
adduser worker
usermod -aG sudo worker
```

iniciar script:

```bash
yarn global add ohio-covid-toolkit
su worker
screen
```

presiona espacio, ahora estás en una sesión de screen.

luego presiona `Ctrl A` + `Ctrl D` para salir, y `screen -r` te devuelve.
a veces se congela, así que mantén un ojo puesto.

## Desarrollo

Si quieres contribuir, eso es fantástico.

1. Sigue las instrucciones anteriores para instalar las dependencias
2. `yarn` para instalar las dependencias del paquete

luego, puedes:

- `yarn start <2captcha token>` - para ejecutar main.js
- `yarn watch <2captcha token>` - para ejecutar main.js y vigilar el árbol de archivos fuente por cambios y recargar
