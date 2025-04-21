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

## 1. Crear un parcial de articles que se encuentra en index
crear un archivo _article.html.erb en articles folder y renderizarlo en index de articles
```
<%= render "article" %>

```
Debe funcnionar de la misma manera que antes

## 1. Renderizar el article en show 
una vez creado el parcial en articles folder y renderizarlo en el profile del user o show
```
<%= render "articles/article" %>

```
No va a funcnionar 
## Para resolverlo en el controlador de usuarios en show method se puede agregar esta linea 
```
@articles = @user.articles
```

### O en el each en lugar de @articles, cambiarlo por obje y en el render 
```
<%= render "articles/article", obj: articles %>

```
Hacer commits de los cambios

## Crear el index de users 
en el controlador de usuarios 

```
def index 

@users = User.all
end 
```
Luego crear una vista en views/users/index 
tambien se puede agregar link a los usuarios

```
<%= link_to "Bloggers", users_path  %> 
```
### El contenido Es similar a los articles 

```
<%= link_to gravatar_for(user, size: 150) %> 
<%= pluralize(user.articles.count, "article")   %> 
<%= link_to "View Profile", user  %> 
<%= link_to "Edit profile", edit_user_path(user)  %> 


<%= time_ago_in_words(article.created_at) %> 
<%= time_ago_in_words(user.created_at) %> 


 
```


# Clean up layout 

## Debajo del gravatar en show de users

```
<%= link_to "Edit youy profile", edit_user_path(quser)  %> 
```
## Hacer que cuando el usuario edite su perfil  redirija a el usuario

```
redirect_to user_path
o 
@user 
```
### Agregar link a el usuario en by nombre de usuario


```
<%= if article.user %> 
<%= link_to article.user.name, user_path(article.user) %> 
<%= end %> 
```
# Pagination 

## Instalar la gema al genfile

```
gem 'will_paginate', '~> 4.0'

```
[Link a wiil_pagy](https://github.com/mislav/will_paginate)

### En article controller 
```
 @article =   Article.paginate(page: params[:page], per_page: 50)
```
en views de articles
```
<%= will_paginate @articles, container: => false %>

```
### Mismo codigo para users en show controller
```

 @article =   @user.articles.paginate(page: params[:page], per_page: 50)
```
 ```
<%= will_paginate @users, container: => false %>

```
# Add login form
```

```












































































