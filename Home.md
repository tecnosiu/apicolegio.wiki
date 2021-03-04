### **# Wiki**
Ejemplos de consumo en Postman de la Apicolegio

## 1. Obtener todos los estudiantes 
Método: GET
http://127.0.0.1:8000/api/students/

## 2.Crear un Estudiante
Método: POST 
http://127.0.0.1:8000/api/students/ 
Body: raw 
Format: Json/ApplicationJson

	{

	   "nombre" : "Gabriel Diaz",

	   "curso" : "Primero"
    }



## 3. Buscar un Estudiante con id=3
Método: GET
http://127.0.0.1:8000/api/students/3

## 4. Borrar un Estudiante con id=3
Método: DELETE
http://127.0.0.1:8000/api/students/3

## 5. Actualizar datos de un Estudiante con id=1
Metodo: PUT 
http://127.0.0.1:8000/api/students/1
Body: raw 
Format: Json/ApplicationJson
	{

	   "nombre" : "Jesus Campos",

	   "curso" : "Segundo"
    }


## 7. Registrar Nota de un estudiante
Método: POST
http://127.0.0.1:8000/api/notas/
Body: raw 
Format: Json/ApplicationJson
{

	    "student_id" : "1",
            "grado" : "3",
            "seccion" : "B",
            "asignatura" : "Fisica",
            "profesor" : "Eugenio Ferrer",
            "nota" : "20"
	
}

## 9. Actualizar una Nota con id=3
Método: POST
http://127.0.0.1:8000/api/notas/3
{
            "nota" : "20"
	
}

## 10. Borrar una Nota con id=3
Método: DELETE
http://127.0.0.1:8000/api/notas/3

## 11. Buscar todas las notas del un estudiantes con id=1
Método: GET
http://127.0.0.1:8000/api/notas_estudiante/1