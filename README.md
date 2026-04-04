# 🚀 GORM Data Types Guide

Uso práctico de `gorm.io/datatypes` para manejar JSON, fechas, tiempo y UUID en Go con GORM.

## 📦 Instalación

```bash
go get gorm.io/datatypes
import "gorm.io/datatypes"

type User struct {
	gorm.Model
	Name       string
	Attributes datatypes.JSON
}

// Crear
DB.Create(&User{
	Name: "json-1",
	Attributes: datatypes.JSON([]byte(`{"name":"jinzhu","age":18}`)),
})

// Consultar
db.Find(&user, datatypes.JSONQuery("attributes").HasKey("name"))
db.First(&user, datatypes.JSONQuery("attributes").Equals("jinzhu", "name"))

type Attribute struct {
	Age int
}

type User struct {
	Name       string
	Attributes datatypes.JSONType[Attribute]
}

user := User{
	Name: "test",
	Attributes: datatypes.NewJSONType(Attribute{
		Age: 18,
	}),
}
DB.Create(&user)

type Tag struct {
	Name string
}

type User struct {
	Name string
	Tags datatypes.JSONSlice[Tag]
}

user := User{
	Name: "test",
	Tags: datatypes.NewJSONSlice([]Tag{
		{Name: "tag1"},
	}),
}
DB.Create(&user)

###################################
go build --tags json1

Notas
SQLite requiere:
go build --tags json1
