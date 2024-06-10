1)nivel 1
En el primer nivel usamos el display:flex;  para indicar que estamos usando el flex-box en cs con la propiedad  justify-content indicamos que alinearemos el contenido del elemento horizontalmente   lo que vamos a mover y con el atributo flex-end  le indicamos la posición a la que lo vamos a mover y en este caso se movería al final de la caja.

![image](https://github.com/cristhian-cz/doc_development/assets/81819778/f9e1b1a3-1e80-4442-89a2-3848f6bd4d97)


2)nivel 2
En este nivel utilizamos el atributo center de la propiedad justify-content para mover las dos ranitas al centro horizontalmente .

![image](https://github.com/cristhian-cz/doc_development/assets/81819778/c63941cd-9d1a-488b-9e8e-15925aea9533)

3)Nivel 3
En este nivel usamos el atributo space-around para separar las ranitas dependiendo de la separacion que tenían entre ellos horizontalmente.

![image](https://github.com/cristhian-cz/doc_development/assets/81819778/1a56c392-c85e-4aab-b6c8-453e8494da41)

4)nivel 4
En este nivel usamos el atributo space-between  para separar las ranitas en el distancia entre ellas en las que se puedan distribuir horizontalmente.

![image](https://github.com/cristhian-cz/doc_development/assets/81819778/f958e70a-9c6a-4d64-b327-d6d415da558b)

5)nivel 5
En este nivel cambiamos la propiedad y usamos align-items que sirve para alinear los elementos verticalmente y usamos el atributo flex-end que nos indica que las ubicaremos en la parte inferior de la caja
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/491cbf60-2b1d-4b32-9ea3-b131437e3e7e)

6)nivel 6
En el nivel 6 usamos la combinación de las dos propiedades justify-content:center y align-items:center para desplazar la rana horizontalmente al centro y luego verticalmente al centro para que se pueda ubicar en el centro de la caja.

![image](https://github.com/cristhian-cz/doc_development/assets/81819778/abfd4305-c685-4214-912f-c1a3e805c933)

7)nivel 7
Aquí usamos la combinación de aling-items:flex-end para ubicar las ranas en la parte inferior verticalmente y luego usamos justify-content:space-around para ubicarlas un espacio con la misma separación entre las ranitas.

![image](https://github.com/cristhian-cz/doc_development/assets/81819778/e4358df0-a7ff-4f03-83ad-69f68f8cce4a)

8)nivel 8
Aquí usamos flex-direction:row-reverse; para darle una dirección a los elementos y usamos el atributo row-reverse para ubicalas en dirección opuesta al texto o de manera invertida.

![image](https://github.com/cristhian-cz/doc_development/assets/81819778/f6fa9416-1adf-4242-978e-ddf259023d69)

9)nivel 9
En este nivel usamos flex-direction:column; para darle una dirección de columna y los ubicamos de arriba hacia  abajo.

![image](https://github.com/cristhian-cz/doc_development/assets/81819778/eb903184-3c0a-4f1f-b12a-a60741f54a21)

10)nivel 10
En este nivel usamos flex-direction:row-reverse  para invertir  las ranas  justify-content:flex-end para que se puedan alinear horizontalmente y queden posicionadas de manera inversa inicialmente.

![image](https://github.com/cristhian-cz/doc_development/assets/81819778/eea44905-bf49-4262-b107-6bcad9524091)


11)nivel 11
Usamos flex-direction:column para ubicar los elemento verticalmente y justify-content:flex-end; para agregarlos a la parte final de la columna

![image](https://github.com/cristhian-cz/doc_development/assets/81819778/a3f4d3db-e2bf-4fcd-b707-c09e481f9ae4)

12)nivel 12
En este nivel usamos flex-direction:column-reverse para invertir los elementos posicionándolos en la columna y justify-content:space-between para repartir el espacio entre ellos que puedan ocupar verticalmente.

![image](https://github.com/cristhian-cz/doc_development/assets/81819778/996dec3e-d594-4814-b041-e7fd2f1a2cd6)

13)nivel 13
Usamos flex-direction:row-reverse  para invertir los valores  luego justify-content:center para centrar los elementos y luego align-items:flex-end para ubicarlos en la parte inferior de la caja.

![image](https://github.com/cristhian-cz/doc_development/assets/81819778/e1e5874a-54e2-4605-a222-642797443201)

14)nivel 14
En este nivel usamos order:2 para ubicar la rana amarilla en la posición 2 del array 
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/ddb7ec42-831a-4dad-84bf-1890e612b55c)

15)nivel 15
Usamos order:-1 para darle la posición inicial a la rana roja 

![image](https://github.com/cristhian-cz/doc_development/assets/81819778/a58135a5-d7a9-42af-9200-09a945c4c5cc)

16)nivel 16
Usamos align-self:flex-end para enviar al final rana amarilla 
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/b3eb2ba4-2343-4608-9c3c-56f61fab75b8)

17)nivel 17
Usamos align-self:flex-end para enviar a la parte final del contenedor y el order:1 para correr las ranitas amarillas en el array a la posición 1
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/4e1f2e5b-e7d8-4715-b0f5-76ce0f6bcf24)

18)nivel 18
Usamos flex-wrap:wrap para poder distribuir y las que quedan amontodanas en la posición horizontal las organiza un nivel mas abajo.
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/bbd7e783-b085-489a-be96-df135550b84a)

19)nivel 19
Usamos flex-wrap:wrap para poder organizar los espacios de las ranas y queden bien distribuidas un nivel mas abajo si están amontonadas y luego flex-direction:column para organizarlas en columnas
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/03fa5ba8-cf04-4b68-bdb7-1d36181cc94f)

20)nivel 20
Usamos esta propiedad con el atributo flex-flow:wrap column que nos simplifica el código y podemos tener el mismo efecto que el nivel 19.
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/bdfd2f8c-73e0-4565-8502-46b6fd469b1a)

21)nivel 21
Usamos align-content:flex-start para organizar las ranas todas en la parte inicial superior y que no queden tan separadas
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/4856809c-726d-4ab5-8d8b-ed5c08d0c4a4)

22)nivel 22
Usamos align-content:flex-end para organizar en la parte inferior las ranas
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/472b5efe-c891-4186-b383-a94649535f99)

23)nivel 23
Usamos flex-direction:column-reverse para invertir las ranas y coincidan los colores luego align-content:center para centrar las ranas.
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/8a34bb4d-23eb-4b4d-9d86-9014b253577b)

24)nivel 24
Usamos flex-flow:column-reverse wrap-reverse para invertir las ranas y la roja quede en la parte inferior el wrap-reverse para organizarlas y que queden las amarillas al lado izquierdo y justify-content:center para centrar las ranas amarillas y align-content:space-between; para que queden en el extremo izquierdo las ranas amarillas.
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/dcb6f844-9a56-49f3-8196-c65f500e843e)

![image](https://github.com/cristhian-cz/doc_development/assets/81819778/26b2f28f-acc4-466d-a2be-f1fe69008b8f)






