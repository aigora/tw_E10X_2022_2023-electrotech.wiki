Bienvenido a tw_E10X_2022_2023-electrotech Wiki!

1. ¿CÓMO FUNCIONA NUESTRO PROGRAMA?
-------------------------------------------

Funcionamiento de nuestro código: Al comenzar el programa (**Inicio.c**) hemos diseñado un menú de Inicio de Sesión donde el usuario tiene la opción de poder registrarse o iniciar sesión. Para ello, el programa utiliza un fichero llamado "usuario.txt". Por cada vez que un usuario decida registrarse, este irá sumando los datos en ese fichero. Para iniciar sesión, el usuario debe de introducir su Nick y contraseña de acuerdo al registro realizado anteriormente. De serie el fichero incorpora una cuenta cuyos datos son:

**Usuario:** ETSIDI   
**Contraseña:** informatica


Tras esto, nos lleva al menú principal en el que se distinguen 5 Apartados: 

Apartado 1: Tipos de Energía 2021-2022 (No Renovables, Renovables, Residuos y Generación Total)

-No Renovables: Combustibles Fósiles (Carbón, Fuel + Gas, Turbina de Gas, Turbina de Vapor, Ciclo Combinado, Cogeneración), Nuclear y Motores Diesel

-Renovables: Hidráulica, Hidroeólica, Eólica, Solar Fotovoltaica, Solar Térmica, Otras Renovables.

-Residuos: Renovables y No Renovables.

-Generación Total: suma de todas y cada una de las fuentes de generación distintas que se registran por Red Eléctrica Española (No Renovables, Renovables, Otra Renovables y Residuos).

Apartado 2: Tipos de Energía 2019-2020 (No Renovables, Renovables, Residuos y Generación Total)

-No Renovables: Combustibles Fósiles (Carbón, Fuel + Gas, Turbina de Gas, Turbina de Vapor, Ciclo Combinado, Cogeneración), Nuclear y Motores Diesel

-Renovables: Hidráulica, Hidroeólica, Eólica, Solar Fotovoltaica, Solar Térmica, Otras Renovables.

-Residuos: Renovables y No Renovables.

-Generación Total:suma de todas y cada una de las fuentes de generación distintas que se registran por Red Eléctrica Española (No Renovables, Renovables, Otra Renovables y Residuos)

Apartado 3: Tipos de Energía 2017-2018 (No Renovables, Renovables, Residuos y Generación Total)

-No Renovables: Combustibles Fósiles (Carbón, Fuel + Gas, Turbina de Gas, Turbina de Vapor, Ciclo Combinado, Cogeneración), Nuclear y Motores Diesel

-Renovables: Hidráulica, Hidroeólica, Eólica, Solar Fotovoltaica, Solar Térmica, Otras Renovables.

-Residuos: Renovables y No Renovables.

-Generación Total: Suma de todas y cada una de las fuentes de generación distintas que se registran por Red Eléctrica Española (No Renovables, Renovables, Otra Renovables y Residuos)


Apartado 4: Elección de una Energía de forma Aleatoria: El programa elige de forma aleatoria uno de los 3 años que estudiamos en las otras 3 secciones anteriores. Una vez el usuario esté de acuerdo en el año seleccionado de forma aleatoria, el programa elegirá de forma aleatoria entre las distintas fuente de energía dando acceso al usuario a comprobar cualquiera de las funciones desarrolladas en los anteriores apartados del programa.

Apartado 5. Salir de la Base de Datos.



2. FUNCIONES:
-----------------------------------------------------------------------------

- void menuPrincipal(); 

Esta función recoge y almacena toda la información relacionada con el menú de inicio.

- void printEnergias();

Confirmación del usuario. (Continuar o Atras)

- void printTiposEnergias();

Dar la opción de seleccionar el tipo de Energía de la que desee obtener mayor información el usuario.

- void printTiposEnergiasNoRenovables();

Dar la opción de seleccionar el tipo de Energía no renovable (Combustibles Fósiles (Carbón, Fuel + Gas, Turbina de Gas, Turbina de Vapor, Ciclo Combinado, Cogeneración), Nuclear y Motores Diesel) de la que desee obtener mayor información el usuario.

- void printCombustiblesFosiles();

Dar la opción de seleccionar el tipo de Combustibles Fósiles (Carbón, Fuel + Gas, Turbina de Gas, Turbina de Vapor, Ciclo Combinado, Cogeneración) de la que desee obtener mayor información el usuario.

- void printCarbon();

Dar la opción de seleccionar que mas desea conocer sobre los Carbón el usuario.

void printMayorValorMesCarbon2021(); --> Devuelve el mayor valor mensual del carbón registrado en el año 2021

void printMayorValorMesCarbon2022(); --> Devuelve el mayor valor mensual del carbón registrado en el año 2022

void printMayorValorMesCarbon2021_2022(); --> Devuelve el mayor valor mensual del carbón registrado entre el año 2021-2022

void printMenorValorMesCarbon2021(); --> Devuelve el menor valor mensual del carbón registrado en el año 2021

void printMenorValorMesCarbon2022(); --> Devuelve el menor valor mensual del carbón registrado en el año 2022

void printMenorValorMesCarbon2021_2022(); --> Devuelve el menor valor mensual del carbón registrado entre el año 2021-2022

void printMediaAnualCarbon2021(); --> Devuelve la media del valor anual del carbón registrado en el año 2021

void printMediaAnualCarbon2022(); --> Devuelve la media del valor anual del carbón registrado en el año 2022

- void printFuelGas();

Dar la opción de seleccionar que mas desea conocer sobre los Fuel + Gas el usuario

void printMayorValorMesFuelGas2021();  --> Devuelve el mayor valor mensual del Fuel + Gas registrado en el año 2021

void printMayorValorMesFuelGas2022();  --> Devuelve el mayor valor mensual del Fuel + Gas registrado en el año 2022

void printMayorValorMesFuelGas2021_2022(); --> Devuelve el mayor valor mensual del Fuel + Gas registrado entre el año 2021-2022

void printMenorValorMesFuelGas2021(); --> Devuelve el menor valor mensual del Fuel + Gas registrado en el año 2021

void printMenorValorMesFuelGas2022(); --> Devuelve el menor valor mensual del Fuel + Gas registrado en el año 2022

void printMenorValorMesFuelGas2021_2022(); --> Devuelve el menor valor mensual del Fuel + Gas registrado entre el año 2021-2022

void printMediaAnualFuelGas2021(); --> Devuelve la media del valor anual del Fuel + Gas registrado en el año 2021

void printMediaAnualFuelGas2022(); --> Devuelve la media del valor anual del Fuel + Gas registrado en el año 2022

- void printTurbinaGas();

Dar la opción de seleccionar que mas desea conocer sobre los Turbina de Gas el usuario

void printMayorValorMesTurbinaGas2021(); --> Devuelve el mayor valor mensual del Turbina Gas registrado en el año 2021

void printMayorValorMesTurbinaGas2022(); --> Devuelve el mayor valor mensual del Turbina Gas registrado en el año 2022

void printMayorValorMesTurbinaGas2021_2022(); --> Devuelve el mayor valor mensual del Turbina Gas registrado entre el año 2021-2022

void printMenorValorMesTurbinaGas2021();  --> Devuelve el menor valor mensual del Turbina Gas registrado en el año 2021

void printMenorValorMesTurbinaGas2022(); --> Devuelve el menor valor mensual del Turbina Gas registrado en el año 2022

void printMenorValorMesTurbinaGas2021_2022(); --> Devuelve el menor valor mensual del Turbina Gas registrado entre el año 2021-2022

void printMediaAnualTurbinaGas2021(); --> Devuelve la media del valor anual del Turbina Gas registrado en el año 2021

void printMediaAnualTurbinaGas2022(); --> Devuelve la media del valor anual del Turbina Gas registrado en el año 2022

- void printTurbinaVapor();

Dar la opción de seleccionar que mas desea conocer sobre los Turbina de Vapor el usuario

void printMayorValorMesTurbinaVapor2021(); Lo mismo que las anteriores pero para Turbina de Vapor

void printMayorValorMesTurbinaVapor2022(); Lo mismo que las anteriores pero para Turbina de Vapor

void printMayorValorMesTurbinaVapor2021_2022(); Lo mismo que las anteriores pero para Turbina de Vapor

void printMenorValorMesTurbinaVapor2021(); Lo mismo que las anteriores pero para Turbina de Vapor

void printMenorValorMesTurbinaVapor2022(); Lo mismo que las anteriores pero para Turbina de Vapor

void printMenorValorMesTurbinaVapor2021_2022(); Lo mismo que las anteriores pero para Turbina de Vapor

void printMediaAnualTurbinaVapor2021(); Lo mismo que las anteriores pero para Turbina de Vapor

void printMediaAnualTurbinaVapor2022(); Lo mismo que las anteriores pero para Turbina de Vapor

- void printCicloCombinado();

Dar la opción de seleccionar que mas desea conocer sobre los Ciclos Combinados el usuario

void printMayorValorMesCicloCombinado2021(); Lo mismo que las anteriores pero para Ciclo Combinado

void printMayorValorMesCicloCombinado2022(); Lo mismo que las anteriores pero para Ciclo Combinado

void printMayorValorMesCicloCombinado2021_2022(); Lo mismo que las anteriores pero para Ciclo Combinado

void printMenorValorMesCicloCombinado2021(); Lo mismo que las anteriores pero para Ciclo Combinado

void printMenorValorMesCicloCombinado2022(); Lo mismo que las anteriores pero para Ciclo Combinado

void printMenorValorMesCicloCombinado2021_2022(); Lo mismo que las anteriores pero para Ciclo Combinado

void printMediaAnualCicloCombinado2021(); Lo mismo que las anteriores pero para Ciclo Combinado

void printMediaAnualCicloCombinado2022(); Lo mismo que las anteriores pero para Ciclo Combinado

- void printNuclear();

Dar la opción de seleccionar que mas desea conocer sobre la Energía Nuclear el usuario

void printMayorValorMesNuclear2021(); Lo mismo que las anteriores pero para Nuclear

void printMayorValorMesNuclear2022(); Lo mismo que las anteriores pero para Nuclear

void printMayorValorMesNuclear2021_2022(); Lo mismo que las anteriores pero para Nuclear

void printMenorValorMesNuclear2021(); Lo mismo que las anteriores pero para Nuclear

void printMenorValorMesNuclear2022(); Lo mismo que las anteriores pero para Nuclear

void printMenorValorMesNuclear2021_2022(); Lo mismo que las anteriores pero para Nuclear

void printMediaAnualNuclear2021(); Lo mismo que las anteriores pero para Nuclear

void printMediaAnualNuclear2022(); Lo mismo que las anteriores pero para Nuclear

- void printMotoresDiesel(); 

Dar la opción de seleccionar que mas desea conocer sobre los motores diesel el usuario

void printMayorValorMesMotoresDiesel2021();  Lo mismo que las anteriores pero para Motores Diesel

void printMayorValorMesMotoresDiesel2022();  Lo mismo que las anteriores pero para Motores Diesel

void printMayorValorMesMotoresDiesel2021_2022();  Lo mismo que las anteriores pero para Motores Diesel

void printMenorValorMesMotoresDiesel2021();  Lo mismo que las anteriores pero para Motores Diesel

void printMenorValorMesMotoresDiesel2022();  Lo mismo que las anteriores pero para Motores Diesel

void printMenorValorMesMotoresDiesel2021_2022();  Lo mismo que las anteriores pero para Motores Diesel

void printMediaAnualMotoresDiesel2021();  Lo mismo que las anteriores pero para Motores Diesel

void printMediaAnualMotoresDiesel2022();  Lo mismo que las anteriores pero para Motores Diesel

- void printTiposEnergiasRenovables();  Lo mismo que las anteriores pero para Motores Diesel

Dar la opción de seleccionar el tipo de Energía renovable (Hidráulica, Hidroeólica, Eólica, Solar Fotovoltaica, Solar Térmica, Otras Renovables) de la que desee obtener mayor información el usuario

- void printHidraulica();

Dar la opción de seleccionar que mas desea conocer sobre la Energía Hidráulica el usuario

void printMayorValorMesHidraulica2021();  Lo mismo que las anteriores pero para Hidraulica

void printMayorValorMesHidraulica2022(); Lo mismo que las anteriores pero para Hidraulica

void printMayorValorMesHidraulica2021_2022(); Lo mismo que las anteriores pero para Hidraulica

void printMenorValorMesHidraulica2021();  Lo mismo que las anteriores pero para Hidraulica

void printMenorValorMesHidraulica2022();  Lo mismo que las anteriores pero para Hidraulica

void printMenorValorMesHidraulica2021_2022();  Lo mismo que las anteriores pero para Hidraulica

void printMediaAnualHidraulica2021();  Lo mismo que las anteriores pero para Hidraulica

void printMediaAnualHidraulica2022();  Lo mismo que las anteriores pero para Hidraulica

- void printHidroeolica();

Dar la opción de seleccionar que mas desea conocer sobre la Energía Hidroeólica el usuario

void printMayorValorMesHidroeolica2021();   Lo mismo que las anteriores pero para Hidroeólica

void printMayorValorMesHidroeolica2022();   Lo mismo que las anteriores pero para Hidroeólica

void printMayorValorMesHidroeolica2021_2022();   Lo mismo que las anteriores pero para Hidroeólica

void printMenorValorMesHidroeolica2021();   Lo mismo que las anteriores pero para Hidroeólica

void printMenorValorMesHidroeolica2022();   Lo mismo que las anteriores pero para Hidroeólica

void printMenorValorMesHidroeolica2021_2022();   Lo mismo que las anteriores pero para Hidroeólica

void printMediaAnualHidroeolica2021();   Lo mismo que las anteriores pero para Hidroeólica

void printMediaAnualHidroeolica2022();   Lo mismo que las anteriores pero para Hidroeólica

- void printEolica();

Dar la opción de seleccionar que mas desea conocer sobre la Energía Eólica el usuario

void printMayorValorMesEolica2021();  Lo mismo que las anteriores pero para Eólica

void printMayorValorMesEolica2022(); Lo mismo que las anteriores pero para Eólica

void printMayorValorMesEolica2021_2022(); Lo mismo que las anteriores pero para Eólica

void printMenorValorMesEolica2021();  Lo mismo que las anteriores pero para Eólica

void printMenorValorMesEolica2022();  Lo mismo que las anteriores pero para Eólica

void printMenorValorMesEolica2021_2022();  Lo mismo que las anteriores pero para Eólica

void printMediaAnualEolica2021();  Lo mismo que las anteriores pero para Eólica

void printMediaAnualEolica2022();  Lo mismo que las anteriores pero para Eólica



- void printSolarFotovoltaica();

Dar la opción de seleccionar que mas desea conocer sobre la Energía Solar Fotovoltaica el usuario

void printMayorValorMesSolarFotovoltaica2021();   Lo mismo que las anteriores pero para Solar Fotovoltaica 

void printMayorValorMesSolarFotovoltaica2022();   Lo mismo que las anteriores pero para Solar Fotovoltaica 

void printMayorValorMesSolarFotovoltaica2021_2022();   Lo mismo que las anteriores pero para Solar Fotovoltaica 

void printMenorValorMesSolarFotovoltaica2021();   Lo mismo que las anteriores pero para Solar Fotovoltaica 

void printMenorValorMesSolarFotovoltaica2022();   Lo mismo que las anteriores pero para Solar Fotovoltaica 

void printMenorValorMesSolarFotovoltaica2021_2022();   Lo mismo que las anteriores pero para Solar Fotovoltaica 

void printMediaAnualSolarFotovoltaica2021();   Lo mismo que las anteriores pero para Solar Fotovoltaica 

void printMediaAnualSolarFotovoltaica2022();   Lo mismo que las anteriores pero para Solar Fotovoltaica 

- void printSolarTermica();

Dar la opción de seleccionar que mas desea conocer sobre la Energía Solar Térmica el usuario


void printMayorValorMesSolarTermica2021();   Lo mismo que las anteriores pero para Solar Térmica 

void printMayorValorMesSolarTermica2022();   Lo mismo que las anteriores pero para Solar Térmica 

void printMayorValorMesSolarTermica2021_2022();   Lo mismo que las anteriores pero para Solar Térmica 

void printMenorValorMesSolarTermica2021();   Lo mismo que las anteriores pero para Solar Térmica 

void printMenorValorMesSolarTermica2022();   Lo mismo que las anteriores pero para Solar Térmica 

void printMenorValorMesSolarTermica2021_2022();   Lo mismo que las anteriores pero para Solar Térmica 

void printMediaAnualSolarTermica2021();   Lo mismo que las anteriores pero para Solar Térmica 

void printMediaAnualSolarTermica2022();   Lo mismo que las anteriores pero para Solar Térmica 


- void printOtrasEnergiasRenovables();

Dar la opción de seleccionar que mas desea conocer sobre otras Energías Renovables el usuario


void printMayorValorMesOtrasEnergiasRenovables2021();   Lo mismo que las anteriores pero para Otras Energías Renovables

void printMayorValorMesOtrasEnergiasRenovables2022();   Lo mismo que las anteriores pero para Otras Energías Renovables

void printMayorValorMesOtrasEnergiasRenovables2021_2022();   Lo mismo que las anteriores pero para Otras Energías Renovables

void printMenorValorMesOtrasEnergiasRenovables2021();   Lo mismo que las anteriores pero para Otras Energías Renovables

void printMenorValorMesOtrasEnergiasRenovables2022();   Lo mismo que las anteriores pero para Otras Energías Renovables

void printMenorValorMesOtrasEnergiasRenovables2021_2022();   Lo mismo que las anteriores pero para Otras Energías Renovables

void printMediaAnualOtrasEnergiasRenovables2021();   Lo mismo que las anteriores pero para Otras Energías Renovables

void printMediaAnualOtrasEnergiasRenovables2022();   Lo mismo que las anteriores pero para Otras Energías Renovables

- void printResiduos();

Dar la opción de seleccionar el tipo de Residuos ( Renovables o No Renovables) de la que desee obtener mayor información el usuario

- void printResiduosRenovables(); 

Dar la opción de seleccionar que mas desea conocer sobre Residuos Renovables el usuario

void printMayorValorMesResiduosRenovables2021();    Lo mismo que las anteriores pero para Residuos Renovables

void printMayorValorMesResiduosRenovables2022();    Lo mismo que las anteriores pero para Residuos Renovables

void printMayorValorMesResiduosRenovables2021_2022();    Lo mismo que las anteriores pero para Residuos Renovables

void printMenorValorMesResiduosRenovables2021();    Lo mismo que las anteriores pero para Residuos Renovables

void printMenorValorMesResiduosRenovables2022();    Lo mismo que las anteriores pero para Residuos Renovables

void printMenorValorMesResiduosRenovables2021_2022();    Lo mismo que las anteriores pero para Residuos Renovables

void printMediaAnualResiduosRenovables2021();    Lo mismo que las anteriores pero para Residuos Renovables

void printMediaAnualResiduosRenovables2022();    Lo mismo que las anteriores pero para Residuos Renovables

- void printResiduosNoRenovables();

Dar la opción de seleccionar que mas desea conocer sobre Residuos No Renovables el usuario

void printMayorValorMesResiduosNoRenovables2021();    Lo mismo que las anteriores pero para Residuos No Renovables

void printMayorValorMesResiduosNoRenovables2022();    Lo mismo que las anteriores pero para Residuos No Renovables

void printMayorValorMesResiduosNoRenovables2021_2022();    Lo mismo que las anteriores pero para Residuos No Renovables

void printMenorValorMesResiduosNoRenovables2021();    Lo mismo que las anteriores pero para Residuos No Renovables

void printMenorValorMesResiduosNoRenovables2022();    Lo mismo que las anteriores pero para Residuos No Renovables

void printMenorValorMesResiduosNoRenovables2021_2022();    Lo mismo que las anteriores pero para Residuos No Renovables

void printMediaAnualResiduosNoRenovables2021();    Lo mismo que las anteriores pero para Residuos No Renovables

void printMediaAnualResiduosNoRenovables2022();    Lo mismo que las anteriores pero para Residuos No Renovables


- void printGeneracionTotal();

Dar la opción de seleccionar que mas desea conocer sobre la Generación Total el usuario

void printMayorValorMesGeneracionTotal2021();     Lo mismo que las anteriores pero para Generación Total

void printMayorValorMesGeneracionTotal2022();     Lo mismo que las anteriores pero para Generación Total

void printMayorValorMesGeneracionTotal2021_2022();     Lo mismo que las anteriores pero para Generación Total

void printMenorValorMesGeneracionTotal2021();     Lo mismo que las anteriores pero para Generación Total

void printMenorValorMesGeneracionTotal2022();     Lo mismo que las anteriores pero para Generación Total

void printMenorValorMesGeneracionTotal2021_2022();     Lo mismo que las anteriores pero para Generación Total

void printMediaAnualGeneracionTotal2021();     Lo mismo que las anteriores pero para Generación Total

void printMediaAnualGeneracionTotal2022();     Lo mismo que las anteriores pero para Generación Total


int numerodelineas();   Esta función se encarga de una primera apertura de los ficheros de energías disponibles y cuenta el numero de líneas hasta finalizar dicho fichero.

void printAleatorioAnualidad();   El programa escoge de forma aleatoria uno de los pares de años definidos y permite al usuario si continua con la elección o decide salir al menú principal.

void printAleatorioEnergia();    El programa selecciona de forma aleatoria una de las fuentes de energía entre los años 2021-2022 y muestra en pantalla la información a conocer de dicha fuente de energía, permitiendo interactuar con las funciones de los anteriores apartados correspondientes a sus años.

void printAleatorioEnergia2019_2020();    El programa selecciona de forma aleatoria una de las fuentes de energía entre los años 2019-2020 y muestra en pantalla la información a conocer de dicha fuente de energía, permitiendo interactuar con las funciones de los anteriores apartados correspondientes a sus años.

void printAleatorioEnergia2017_2018(); El programa selecciona de forma aleatoria una de las fuentes de energía entre los años 2017-2018 y muestra en pantalla la información a conocer de dicha fuente de energía, permitiendo interactuar con las funciones de los anteriores apartados correspondientes a sus años.


3. ESTRUCTURAS:
-------------------------------------------
typedef struct
{
    float m, a;
}fecha;     Estructura donde almacenamos las fechas correspondientes a cada una de las fuente de energía que nos proporciona el fichero.


typedef struct
{
    char tipo[20];
    float datos[24]; 
}Energia;    Estructura donde almacenamos los datos correspondientes a cada una de las fuente de energía que nos proporciona el fichero.


typedef struct
{
	char nombre[100];
	char contrasena[100];
}usuario;   Estrucutra donde almacenamos el nombre y la contraseña del usuario.


4. CÓDIGO:
-------------------------------------------
- Inicio.c (Inicio del Programa).

Desde este archivo comienza el programa, empezando con el inicio de sesión o registro del usuario. Tras esto, nos llevará al menú principal de la Base de Datos.

- Funciones.h (CABECERA)

Funcionamiento de funciones.h: Agrupa todas las funciones mencionadas anteriormente.

- Funciones.c (CÓDIGO FUENTE)

Funcionamiento de funciones.c: Desarrollo de todas las funciones definidas anteriormente.



5. FICHEROS:
-------------------------------------------
- generacion_por_tecnologias_17_18_puntos --> Fichero del cual leemos la información desde Enero de 2017 a Diciembre de 2018.

- generacion_por_tecnologias_19_20_puntos --> Fichero del cual leemos la información desde Enero de 2019 a Diciembre de 2020.

- generacion_por_tecnologias_21_22_puntos --> Fichero del cual leemos la información desde Enero de 2021 a Diciembre de 2022.






