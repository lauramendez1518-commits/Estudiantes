# Estudiantes
Codigo notas estudiantes
def notas_estudiantes():
 
    n = int(input("\nIngrese el número de estudiantes: "))
 
    estudiantes_aprobados = []
 
    datos = input("\nIngrese los datos: ")
    datos_est = datos.split()
 
    nombres = []
    notas = []
    for i in range(0, 2*n, 2):
        nombres.append(datos_est[i])
 
    for i in range(1, 2*n, 2):
        notas.append(float(datos_est[i]))
 
    for i in range(len(notas)):
        if notas[i] >= 3:
            estudiantes_aprobados.append(nombres[i])
   
    print(estudiantes_aprobados)
 
notas_estudiantes()
 
