# Salary Survey 2021 - Ask a Manager

La iniciativa [Ask a Manager](https://www.askamanager.org/2021/04/how-much-money-do-you-make-4.html)nos permite conocer a través de encuestas realizadas el salario de personas en su mayoría en Estados Unidos y otras partes del mundo. 

Los datos disponibles y utilizados en el análisis a continuación se encuentran en la siguiente ruta: [data_salary_survey_ask_a_manager](https://docs.google.com/spreadsheets/d/1IPS5dBSGtwYVbjsfbaMCYIWnOuRmJcbequohNxCyGVw/edit?resourcekey#gid=1625408792)

#### Dashboard generado

<img width="996" alt="image" src="https://user-images.githubusercontent.com/92416839/153792221-b0f9cdbc-7b0b-419e-a5b1-c93e891599fa.png">

<img width="1000" alt="image" src="https://user-images.githubusercontent.com/92416839/153795234-7f079d13-1b79-4427-8d0b-55121aada596.png">

<img width="999" alt="image" src="https://user-images.githubusercontent.com/92416839/153795289-90dcdcf2-fa53-4cfa-80ae-84f730916ba8.png">


#### Variables en Base de Datos Original

| Nombre de variable                       | Tipo de Variable   | Descripción de variable                                      |
| ---------------------------------------- | ------------------ | ------------------------------------------------------------ |
| Timestamp                                | Fecha/hora         | Fecha y hora de captura de la encuesta                       |
| How old are you?                         | texto              | Grupo de edad                                                |
| Industry                                 | texto              | Industria                                                    |
| Job title                                | texto              | Cargo que desempeña                                          |
| Additional context on job title          | texto              | Contexto adicional frente al cargo                           |
| Annual salary                            | numérica           | Salario anual                                                |
| Other monetary comp                      | numérica           | Otros componentes salariales                                 |
| Currency                                 | texto              | Moneda                                                       |
| Currency - other                         | texto              | Se especifica otra moneda no disponible en la lista anterior |
| Additional context on income             | texto              | Contexto adicional frente al ingreso                         |
| Country                                  | texto (geográfica) | País                                                         |
| State                                    | texto (geográfica) | Estado                                                       |
| City                                     | texto (geográfica) | Ciudad                                                       |
| Overall years of professional experience | texto              | Años de experiencia laboral general                          |
| Years of experience in field             | texto              | Años de experiencia en el campo                              |
| Highest level of education completed     | texto              | Nivel de educación más alto alcanzado                        |
| Gender                                   | texto              | Género                                                       |
| Race                                     | texto              | Raza                                                         |

#### Variables luego de limpieza y modelamiento

| Nombre de variable                       | Tipo de Variable                    | Descripción de variable                                                                   |
| ---------------------------------------- | ----------------------------------- | ----------------------------------------------------------------------------------------- |
| id                                       | numérico                            | Identificación generada para facilitar conteo y análisis                                  |
| Timestamp                                | Fecha/hora                          | Fecha y hora de captura de la encuesta                                                    |
| How old are you?                         | texto                               | Grupo de edad                                                                             |
| Industry                                 | texto                               | Industria                                                                                 |
| Job title                                | texto                               | Cargo que desempeña                                                                       |
| Additional context on job title          | texto                               | Contexto adicional frente al cargo                                                        |
| Annual salary                            | numérica                            | Salario anual                                                                             |
| Other monetary comp                      | numérica                            | Otros componentes salariales                                                              |
| Currency                                 | texto                               | Moneda                                                                                    |
| Currency - other                         | texto                               | Se especifica otra moneda no disponible en la lista anterior                              |
| TRM\_COP                                 | TRM de la fecha a pesos colombianos | TRM de la fecha de captura de la encuenta para conversión de salarios a pesos colombianos |
| Annual salary\_COP                       | Salario anual COP                   | Salario anual convertido a pesos colombianos                                              |
| Additional context on income             | texto                               | Contexto adicional frente al ingreso                                                      |
| Country                                  | texto (geográfica)                  | País                                                                                      |
| State                                    | texto (geográfica)                  | Estado                                                                                    |
| City                                     | texto (geográfica)                  | Ciudad                                                                                    |
| Overall years of professional experience | texto                               | Años de experiencia laboral general                                                       |
| Years of experience in field             | texto                               | Años de experiencia en el campo                                                           |
| Highest level of education completed     | texto                               | Nivel de educación más alto alcanzado                                                     |
| Gender                                   | texto                               | Género                                                                                    |
| Race                                     | texto                               | Raza                                                                                      

#### Proceso para limpieza y modelamiento de datos

**Limpieza de campo de país y ciudad**

Utilizando Python se realizó limpieza del campo de país homologando todas las posibles respuestas de los encuestados y que correspondían al mismo país pero podrían estar escritos de diferentes formas.

Se generó un diccionario con el valor de la respuesta en el campo país y el valor correcto por el cuál debería ser reemplazado.
Para obtener todas las posibles opciones se realizó un distinct o unique del campo Country para conocer todos los posibles valores en el campo y se ordenaron alfabéticamente para identificar fácilmente las duplicidades de formas de escribir un mismo país.

A continuación un ejemplo de algunas opciones encontradas:
<img width="549" alt="image" src="https://user-images.githubusercontent.com/92416839/153796683-685c71fa-078f-42e4-be46-e0ad28037e82.png">

`data2 = data.replace(dic_countries)`

Con respecto al campo ciudad se identificaron más de 5.000 diferentes opciones únicas de ciudades, por lo tanto el archivo con el país homologado se llevó a excel para poder continuar las depuraciones. 
Tomando como referente todos los posibles valores únicos se comienza de forma manual a filtrar y homologar las posibles ciudades hasta lograr un nivel de homologacion aceptable.

**Crear campo salario anual convertido a pesos colombianos.**

Primero se identifica en el campo currency la moneda en la cual se encuentra registrada el salario asociado, luego con ayuda de Google se busca la TRM del día en que se respondió la encuesta (27-28 de abril de 2021) y se registra en el campo nuevo creado TRM_COP.
Una vez se cuenta con esta informació para todos los registros se realiza la multiplicacion de TRM_COP y Annual Salary, y se registra en el nuevo campo Annual Salary_COP.

**Otras homologaciones**

El campo Industry también debió homologarse de forma manual (de la misma forma como se trabajó con la ciudad) para poder lograr análisis pertinentes.

De la misma forma se eliminaron de la base de datos inicial aquellos registros con inconsistencias que no permitían homologar y además generaban problemas en variables numéricas como el salario. A continuación algunos ejemplos:

![image](https://user-images.githubusercontent.com/92416839/153797440-d77bb401-dbf1-43ec-942c-69e90e886120.png)
