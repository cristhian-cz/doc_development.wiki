Grid garden
1)nivel 1
Usamos grid-column-start:3 para ubicar de izquierda a derecha el tercer puesto 
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/b2fd38bb-7664-4908-8357-f8c23193a400)

2)nivel 2
Usamos grid-column-start:5 para envenenar las hierbas que se encuentran en la quinta posición
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/fbeff185-7ffd-4dd7-b553-2770b6f9cca0)

3)nivel 3
Usamos grid-column-end:4 para extender el agua 3 veces a la derecha del jardín
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/79731381-a5fd-4162-bc2b-ed121b46538d)

4)nivel 4
Usamos grid-column-end:2 para extender el agua tres veces desde la segunda casilla hasta la cuarta en el jardín
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/707076c8-07b5-4544-9700-e1e07ee6b0c5)

5)nivel 5
Usamos grid-column-end:-2 para darle valores negativos hasta el segundo pundo le indicamos al array que terminara en la casilla total restándole 2 
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/ecf07eff-1130-412f-9019-58d159786b8a)

6)nivel 6
Usamos grid-column-start:-3 para establecer un valor negativo y cuenta devolviendo y cuando pasa al nivel cero le da la vuelta al array del jardín
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/22e8b764-cd04-4b41-8c2d-9959087673ec)

7)nivel 7
Usamos grid-column-end:span 2 con span solo valores positivos para indicar desde la posición inicial a donde queremos llegar
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/91179b43-568c-477a-a9d8-518ee843b83e)

8)nivel 8
Usamos grid-column-end:span 5 para finalizar hasta la posición 5 con span y regar las zanahorias
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/eacd4026-43db-42b8-a787-9dd4dcd529ec)

9)nivel 9
Usamos grid-column-start:span 3  para establecer la anchura del elemento con respecto a la posición final.
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/6ec3ffd0-5570-48b3-bb6d-194c46c9ce1d)

10)nivel 10
Usamos grid-column:4/6 para establecer el inicio de la posición desde la posición 4 y vamos hasta el 6.
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/8fb496df-c235-42a2-95b6-2414187ebd4b)

11)nivel 11
Usamos grid-column:2/span 3 para combinar span y llegar hasta la posición 3 del array
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/d88f31ab-8d9e-4f9c-8c9a-0af5871c821a)

12)nivel 12
Usamos grid-row-start:3 para ir de manera vertical a la posición 3 del array
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/8b77bcd2-ef7b-4a13-8d7a-08e0aa32d4c3)

13)nivel 13
Usamos grid-row:3/6 para ir de la posición 3 hasta la 6 verticalmente
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/4c04108e-4ba8-4a33-8a1c-e2c9247f7427)

14)nivel 14
Usamos grid-column:2 para indicar la posición de la columna 2 y grid-row:5; para posicionarlo en la fila 5.
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/5c582986-f789-4bb5-a24d-bf1beb6e4b20)

15)nivel 15
Usamos grid-column:2/span 4 para abarcar desde la posición 2 hasta la 4 de la columna y grid-row:1/span 5 para abarcr hasta la fila 5
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/7ddfe4c6-d445-4515-b3e2-da08fe41a114)

16)nivel 16
Usamos grid-area: 1/2/span 3/span 4; para abreviar el código y expandir el área apartir de la columna 2 hasta la fila 3
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/e8ca1ca3-ab50-462d-86c0-e0a9e86ed898)

17)nivel 17
Usamos grid-area:2/3/span 3/span 3 para cubrir las zonas faltantes
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/54a3bf16-3339-46a6-882c-2dcde4ef9add)

18)nivel 18
Usamos order:1 para ir a posicionar un elemento de acuerdo a su posición en el array
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/2da76a54-7f9e-4f5a-971b-4cadbea2df7c)

19)nivel 19
Usamos order:-1 para cambiar el orden del veneno en el jardín
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/58f57add-71be-4796-8ab7-0614b7f3ddc2)

20)nivel 20
Usamos grid-template-columns:50% para establecer el ancho de las columnas
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/55e7d82f-87be-473d-9d4d-0091e56a6521)

21)nivel 21
Usamos grid-template-columns:repeat(8,12.5%) para aumentar las columnas a 8 con un 12.5%
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/6540fac4-e633-413c-b24e-abe29645ee49)

22)nivel 22
Usamos grid-template-columns:100px 3em 40% para darle un tamaño en diferente formar como porcentaje em y pixeles
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/4c1301b9-7652-49aa-802e-d81d25d7337b)

23)nivel 23
Usamos grid-template-columns:1fr 5fr para probar la unidad de medidad  fr para separa las malas hierbas
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/695172d6-468a-45e1-a344-6e12401d5938)

24)nivel 24
Usamos grid-template-columns:50px repeat(3,1fr)50px para repetir tres veces a una fracion de la mitad.
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/9f1cc407-085d-446f-8f4b-290599a3c951)

25)nivel 25
Usamos grid-template-columns:75px 3fr 2fr para obtener  la tercera parte de las zanahoria y el resto para las 2/5 parte de las venenosas.
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/8fdc080a-c440-492c-a7f9-f45748337e6e)

26)nivel 26
Usamos grid-template-rows:repeat(4,12.5px) 1fr para crear la 5 filas y regar el resto de zanahorias
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/6572f31e-b834-4887-a594-332079615e84)

27)nivel 27
Usamos grid-template:60%/200px con el 60% de la parte superio y el tamaño de 200 px
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/89d7be4d-9e55-4432-9037-137f9e9b9695)

28)nivel 28
Usamos grid-template:1fr 50px/20% 80% para sacar el 20 %del lado izquierdo de la yerbas malas y usamos el resto 80% para las zanahorias
![image](https://github.com/cristhian-cz/doc_development/assets/81819778/b67bbed5-d2fc-4601-b104-90390e462dbd)

