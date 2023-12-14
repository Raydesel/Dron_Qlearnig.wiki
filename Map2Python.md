# Map2Python

Para cargar a Python el mapa y generar rutas con Bézier y B-spline

**Primero**

Se ***guarda*** el `mapa.png` en la ruta donde está el **script Python** 

```python
/home/user/Documents/q_learning_dron
```

**Segundo**

Se agrega el nombre del `mapa.png` en los parámetros del código 

```python
imagen = 'Mapa20x20pxl.png'
```

**Tercero**

En la variable llamada como `img_edos`, se obtienen las siguientes representaciones

### laberinto.world
![Selection_055](https://github.com/Raydesel/Dron_Qlearnig/assets/75050981/dda42593-fb81-47b5-8210-e2ee007e271b)

### casa.world
![Selection_093](https://github.com/Raydesel/Dron_Qlearnig/assets/75050981/0da7abf6-17e7-4f32-a4e9-5b064c53725c)

se configuran los siguientes parámetros y listo

```python
starting_location = '399'
ending_location = '45'
```