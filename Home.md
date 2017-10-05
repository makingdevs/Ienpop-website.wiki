# ¡Bienvenido a wiki de Ienpop-website!

### IENPOP WEBSITE
En el sitio se realizo:
 
- Diseño del sitio web, con colores contrastes (azul y blanco), evitar saturación de texto y el tamaño de la fuente grande. 
- Visualización de los cursos por sectores, los cuales son: Sector A (libreta internacional), sector B (Pescadores), sector C (Turístico) y sector D (Plataformas y barcasas).
- Visualización de cada uno de los cursos impartido por el IENPOP de acuerdo a su sector, en categorías que puede ser libreta o certificación con excepción de plataformas y barcasas.
- Visualización de las sedes, junto con información de contacto y mapa de Google correspondiente a cada una. 
- Mostrar los encargados activos que no cuentan con una sede asignada, se mostrará su nombre y la zona en que laboran. 
- Un formulario para el envío de correos electrónicos 
- Envío de correos de acuerdo a la sede que se selecciono con copia a la oficina central en la Ciudad de México. 
- Agregar google analytics al sitio web.
- Agregar video que representa a IENPOP, en la página principal del sitio.
- Agregar visibilidad al sitio IENPOP, que sea de fácil acceso.    
- Agregar imágenes propias de IENPOP al sitio, que se muestran en las vistas de sedes, contacto y quiénes somos. 
- Agregar logo de IENPOP en la página principal.
- Mostrar la página pública.

## Para levantar el ambiente es necesario instalar lo siguiente:

 - rbenv : Es un administrador de versiones de Ruby. La versión de Ruby que se utilizó es la 2.4.0

```ruby
brew install rbenv
rbenv install -l
rbenv install 2.4.0 
```
Agregar ~/.rbenv/bin al $PATH

```ruby
echo ‘export PATH=“$HOME/.rbenv/bin:$PATH”’ >> ~/.zshrc
echo ‘eval “$(rbenv init -)”’ >> ~/.zshrc
```
- Sinatra: Para el desarrollo de aplicaciones ligeras y flexibles.

```ruby
gem install sinatra

```

- Bundler: Bundler nos provee de un entorno en Ruby para instalar gemas y sus versiones correspondientes.
```ruby
gem install bundler

```

Para empezar a usarlo solo es necesario correr el siguiente comando: 
```ruby
bundle init
```
Y para descargar las gemas, corremos:

```ruby
bundle install
```

**Nota**
Es el ambiente de desarrollo es necesario configurar las siguientes variables de entorno para la configuración de la base de datos

```shell
export SIYEN_USERNAME_DB="makingdevs"
export SIYEN_HOST_DB="localhost"
export SIYEN_DB="ienpop"
export SIYEN_PASSWORD_DB="makingdevs"
export SIYEN_ENCODING_DB="utf8"
export API_KEY
```
Para la configuración del envío de los datos, se externalizaron las siguientes variables de entorno:

```ruby
export ADDRESS_MAIl
export PORT_MAIL 
export AUTHENTICATION = plain
export USER_NAME
export PASSWORD_MAIL
export ENABLE_STARTTLS_AUTO = true
```

Para la visualización de los mapas de google, se externalizo la api_key

## Archivo de configuración
Para un ambiente de desarrollo, se externalizaron para la configuración los datos: de la base, para el envío de correo electrónico, la api key, el id analytics, y las llaves del capcha por medio de un archivo <code>config.yml</code>

**Nota**
Para el despliegue en cualquier ambiente, el archivo de configuración no se especifica los ambientes, ejemplo:
```ruby
foo: production
   be: be
bar: bar

```

Por lo cual, el archivo yaml en un ambiente de desarrollo contiene lo siguiente:
```ruby
db:
  siyen_username_db: "user_db"
  siyen_host_db: "direcci-on_ip"
  siyen_db: "db"
  siyen_password_db: "password_db"
  siyen_encoding_db: "utf8"
mail:
  server_mail: "server_mail"
  port_mail: 587
  authentication: plain
  user_name: "user_name"
  password_mail: "password_email"
  enable_starttls_auto: "true"
  address_mail: "correo"
maps:
  api_key: "api_key"    
  id_analytics: "id_analytics"
capcha:
  site_key: "site_key"
  secret_key: "secret_key"
```
