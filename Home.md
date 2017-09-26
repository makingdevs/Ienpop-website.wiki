Welcome to the Ienpop-website wiki!
- Diseño del sitio web, con colores contrastes (azul y blanco), evitar saturación de texto y el tamaño de la fuente grande. 
- Visualización de los cursos por sectores, los cuales son: Sector A (libreta internacional), sector B (Pescadores), sector C (Turístico) y sector D (Plataformas y barcasas).
- Visualización de cada uno de los cursos impartido por el IENPOP de acuerdo a su sector, en categorías que puede ser libreta o certificación con excepción de plataformas y barcasas.
- Visualización de las sedes, junto con información de contacto y mapa de Google correspondiente a cada una. Ademas de mostrar a cada uno de los encargados que no cuentan con una sede asignada.
- Formulario de vista de contacto.
- Envío de correos de acuerdo a la sede que se selecciono con copia a la oficina central en la Ciudad de México. 
- Agregar google analytics al sitio web.
- Agregar video o carrusel al home.
- Mejorar la visibilidad de IENPOP.    
- Agregar imágenes propias de IENPOP al sitio. 
- Agregar logo de IENPOP al sitio.
- Mostrar la página pública.

**Para instalar**
 - rbenv : Es necesario instalar rbenv para poder utilizar diferentes versiones de ruby 
```ruby
brew install rbenv
rbenv install -l
rbenv install 2.4.0 
``` 


Configuramos la shell
```ruby
‘export PATH=“$HOME/.rbenv/bin:$PATH”’ >> ~/.zshrc
echo ‘eval “$(rbenv init -)”’ >> ~/.zshrc

```


- Sinatra
```ruby
gem install sinatra

```

- Bundler: Instalamos bundler esto porque nos provee un entorno de Ruby para instalar gemas y las versiones correspondientes que se encuentran en el archivo gemfile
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
Es necesario configurar las siguientes variables de entorno para la configuración de la base de datos

```shell
export SIYEN_USERNAME_DB="makingdevs"
export SIYEN_HOST_DB="localhost"
export SIYEN_DB="ienpop"
export SIYEN_PASSWORD_DB="makingdevs"
export SIYEN_ENCODING_DB="utf8"
export API_KEY
```



```ruby
ENV["ADDRESS_MAIl"]
ENV["PORT_MAIL"]
ENV["AUTHENTICATION"]
ENV["USER_NAME"]
ENV["PASSWORD_MAIL"]
ENV["ENABLE_STARTTLS_AUTO"]
```