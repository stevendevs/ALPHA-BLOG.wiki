# Comando 

```
rails c
```
## Test de connection to articles table
nombre de la clase y desplegamos la coleccion completa con
```
Article.all
```

## Crear uno
agregamos sus atributos
```
Article.create(ttle: "", descroption: "" )
```

## Verificamos su creacion
```
Article.last
```

## Crear a travez de variable o instancia 
```
article = Article.new
article
```
## Agregar sus atributos
```
article.title = ""
article.descripcion = ""
article
```
Los campos están seteados con los valores de title y descripcion 

## Pasar los valores de la consola a la base de datos
```
article.save
Article.all
```


## Otra manera de crear con variables
```
article = Article.new(title: "", description: "")
article.save
Article.all
```


# CRUD en consola (Read, Update, Delete)


```
rails c
```

# Ver un articulo con id especifico

```
Article.find(2)

Article.last

Article.first

article = Article.find(2)

article

articles = Article.all

articles


```
## Geter and seter 
```
article.title
article.description
```
## Update
```
article.description
article.description = "New descripcion"
Article.find(2)
article = Article.new
article.save

```
Los datos se guardan incluso vacío


## Destruir un article especifico
```
Article.find().destroy
```

## Validaciones en el modelo Article
```
  validates :title, presence: true, length: { minimum: 5, maximum: 100 }
    validates :description, presence: true, length: { minimum: 6, maximum: 200 }
  
  end
```
Validaciones de longitud y presencia 
```
 reload!
```
## Crear articulo sin titulo y sin descripcion
```
 article = Article.new
 article.save
```
## Ver mensajes de error 
```
 article.errors.full_messages

```
## Resolver errores
```
 article.title = ""
 article.description = ""
 article.save
```
## Crear articulo sin problema 
```
 article = Article.new(title: "title", description: "description")
 article.save
```














