# Gravatar 

## Para poder usar fotos del correo del usuario
Primero debes crear una cuenta

## Busca how to use Gravata / ruby 
```
rails c

email_address = "kevinalpizar1998@gmail.com"
```
Usar el image hash

```
hash = Digest::MDS.hexdigest(email_address)

image_src = "https://www.gravatar.com/avatar/#{hash}"
```
pegarlo en la web y para cambiar el tamaño ?s=200 por ejemplo

## Crear el codigo para poder mostrarlo en show.html.erb

```
<% gravatar_for @user %>
```
Error porque no se ha creado gravatar_for method

## Crear metodo 
app/helper/application_helper.rb
```
def gravatar(user, options = { size:80 })
email_address = user.email.downcase
hash = Digest::MDS.hexdigest(email_address)
size = options[:size]
gravatar_url =  "https://www.gravatar.com/avatar/#{hash}?s={size}"
image_tag(gravatar_url, alt: user:name)
end
```
80 es el por defecto pero en el show puedo cambiarlo 
```
<% gravatar_for @user, size: 200 %>
```
## Agregar un correo real a un usuario creado 

```
rails c 

user = User.find(3)

user.email = "udemykevinalpizar@gmail.com"

user.save
```
La imaagen debe cambiar si se recarga 

# Desplegar los articulos de ese usuario 
Hay que tomar el mismo formato de articles con sus respectivas accions y agregarlo al show page 
```





