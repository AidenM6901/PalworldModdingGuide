

# Guía de Modding de Palworld
Una guía extensa sobre cómo hacer mods para Palworld. Seré honesto, principalmente la estoy publicando aquí para que me sirva como recordatorio personal.

**NOTA IMPORTANTE**: Casi todo lo que hay aquí ha sido recopilado por mí, ya que lo uso como mis propias notas personales. Así que ve a agradecerle a NorskPL y al [Servidor de Discord de la Comunidad de Modding de Palworld](https://discord.gg/qHTZNcvYsv) por haber hecho todo esto posible.

**OTRA NOTA IMPORTANTE**: Si tienes algún problema, tengo una pequeña sección al final dedicada a los que yo encontré. Si tu problema no está allí, ¡revisa el Discord, también enlazado a continuación!

> [!NOTE]
> - Esto maneja principalmente el intercambio de recursos (asset swapping). Si quieres hacer algo de programación con Blueprints y modificar el código del juego, usa [Esto](https://github.com/localcc/PalworldModdingKit) en su lugar.

# Mis Mods
[Nexus Mods](https://www.nexusmods.com/users/56638927)

# Requisitos
[FModel](https://fmodel.app)

[UnrealPak](https://github.com/allcoolthingsatoneplace/UnrealPakTool)

[Unreal Engine](https://www.unrealengine.com/en-US)

# Extracción de Archivos
Usa [FModel](https://fmodel.app)

# Tutorial de FModel
Ejecuta FModel, haz clic en "Add Undetected game", escribe cualquier nombre e introduce la ruta del directorio del juego Palworld. Haz clic en el botón de más azul.
La versión de Unreal Engine del juego Palworld es 5.1.1, por lo que debes usar la configuración GAME_UE5_1.
Ve a la configuración y activa Local Mapping File.
Selecciona el archivo Mappings.usmap en la ruta del archivo de mapeo.
¡Ahora podrás explorar los archivos del juego y exportar texturas, modelos y demás cosas!

Nota: ¡FModel requiere que .NET 8.0 Desktop Runtime esté instalado en tu computadora!

Créditos a NorskPL en el [Servidor de Discord de la Comunidad de Modding de Palworld](https://discord.gg/qHTZNcvYsv)

# Obtener la versión correcta de Unreal Engine
Versión actual -> Unreal Engine 5.1.1

# Crear el Proyecto de Unreal Engine
Creando y preparando un proyecto mod para Unreal Engine 5.1.1

Selecciona esta configuración y haz clic en crear:
![image](https://github.com/Hecking-Heck/PalworldModdingGuide/assets/33295627/4b96b8ac-c793-4290-b463-c140732670f4)

Después del proceso de carga, aparecerá algo como esto:
![image](https://github.com/Hecking-Heck/PalworldModdingGuide/assets/33295627/eecee855-12f9-4134-bc2c-86d619212c72)

Haz clic en plataformas y selecciona esta configuración:
![image](https://github.com/Hecking-Heck/PalworldModdingGuide/assets/33295627/df2191c0-8cf8-43b6-bd78-5981e0159049)

Ahora ve a la configuración de empaquetado (packaging):
![image](https://github.com/Hecking-Heck/PalworldModdingGuide/assets/33295627/aa4c01a4-a775-4bb7-bc4a-8dad2cfc466b)

Avanzado:
![image](https://github.com/Hecking-Heck/PalworldModdingGuide/assets/33295627/7efa7e52-b083-4596-bbb7-2587649fecd1)

Ahora puedes comenzar a recrear la estructura de carpetas en tu proyecto e importar tus recursos, como texturas png y demás.

# Estructura de Carpetas
Ejemplo de estructura de carpetas correcta:
![image](https://github.com/Hecking-Heck/PalworldModdingGuide/assets/33295627/fe05a961-6227-4f5b-be56-fb0c7dc0ac60)

Si has añadido todos los recursos que deseabas, ahora puedes cocinar el contenido (cook content).
![image](https://github.com/Hecking-Heck/PalworldModdingGuide/assets/33295627/f9ad0d2a-7559-4b75-b578-0e4cf20ce6d9)

Cuando termine el proceso de cocción, ve a la carpeta de tu proyecto, abre la carpeta Saved y luego abre la carpeta Cooked.
![image](https://github.com/Hecking-Heck/PalworldModdingGuide/assets/33295627/5f45b76e-e6e5-4523-83e1-254e5c736609)
![image](https://github.com/Hecking-Heck/PalworldModdingGuide/assets/33295627/44e763c5-8afe-40fa-97d2-3c6d8240e96a)

Aquí estarán tus archivos uasset y uexp.

# Crear un archivo PAK
Creación del archivo .pak del mod

Necesitarás UnrealPak para esto.

Extrae el zip de UnrealPak y crea una nueva carpeta con el nombre projectnamehere_P

Recrea la estructura de carpetas para que se vea igual que como la ves en fmodel.

Arrastra los archivos uasset y uexp desde tu carpeta cocinada a las carpetas correspondientes.

Ahora arrastra la carpeta con el nombre projectnamehere_P dentro de UnrealPak-With-Compression.bat

Generará el archivo pak de tu mod con el nombre projectnamehere_P

Mueve ese archivo pak del mod a Palworld\Pal\Content\Paks y ejecuta el juego.

![image](https://github.com/Hecking-Heck/PalworldModdingGuide/assets/33295627/3e5d53c4-6dab-458c-b309-1b464fce7fd9)
![image](https://github.com/Hecking-Heck/PalworldModdingGuide/assets/33295627/b3ce77af-cc9b-4a04-b451-99fefd6bad40)
![image](https://github.com/Hecking-Heck/PalworldModdingGuide/assets/33295627/53b45ef5-c7c6-485d-9f03-3600a2c62d8e)
![image](https://github.com/Hecking-Heck/PalworldModdingGuide/assets/33295627/a2c84d0d-dce0-4ad0-a684-0cac5cb4c4e3)

# Ejemplo de Mod
Ejemplo de Mod (incluye estructura de carpetas y unrealpak)
Estos se pueden encontrar en el repositorio, se llaman UnrealPak.zip y PalworldModExample.zip

# Notas de Empaquetado
Configuración de empaquetado para tu proyecto mod de Unreal Engine 5.1.1

Usar solo archivo Pak
Empaquetado --> Avanzado ---> Cocinar todo en el directorio de contenido del proyecto

# Notas sobre los Nombres de Texturas
Nombres de texturas:

<Texturenamehere>_B = Textura base

<Texturenamehere>_M = MRAO (MetallicRoughnessOcclusionSpecular)

<Texturenamehere>_N = Mapa Normal (Normal Map)

El mapa normal se puede crear con software en línea o con Crazybump
Tutorial de creación de MRAO: https://dev.epicgames.com/community/learning/tutorials/6Gn5/creating-mrao-textures-using-free-software

(Continuaré añadiendo información a esto a medida que aprenda y entienda mejor lo que estoy haciendo)

# Kit de Modding
Kit de Modding Original - https://github.com/localcc/PalworldModdingKit

Mi Fork personal del Kit de Modding - https://github.com/Hecking-Heck/PalworldModdingKit

# Un video genial sobre cómo hacer intercambio de modelos en Palworld
Hecho por Sleepyhead08 en el [Servidor de Discord de la Comunidad de Modding de Palworld](https://discord.gg/qHTZNcvYsv)

[Ver el video](https://youtu.be/NESKhITrbgI?si=lNH2VNSbBFYKQ-Hc)

# ¿Quieres modificar un Servidor Dedicado de Steam para Palworld?
[Guía de Modding para Servidor Dedicado de Steam de Palworld](https://forums.nexusmods.com/topic/13466235-how-to-enable-steam-dedicated-server-mods-for-palworld/)

# Problemas y Soluciones

PROBLEMA 1 - MODO HOMBRE DE PALITOS (STICKMAN MODE)

![image](https://github.com/Hecking-Heck/PalworldModdingGuide/assets/33295627/94a06ecd-a81b-404b-bbee-d457d8fde274)

Si te sucede esto, ¡tengo una solución!

Tuve un problema con la escala; cambié la configuración del importador .psk en Blender para que no redujera la escala (Scale Down).

![image](https://github.com/Hecking-Heck/PalworldModdingGuide/assets/33295627/c385bec0-bd59-4242-80e5-ee83e7566eb9)

Luego, al exportar, reduje la escala de todo el FBX a 0.01.

![image](https://github.com/Hecking-Heck/PalworldModdingGuide/assets/33295627/630f2487-c458-42f9-a083-273ae55f3d37)

Después de hacer esto, mi malla (mesh) en el juego ya no se veía como un hombre de palitos.

# Notas Finales

Usando todos los pasos anteriores logré hacer un mod de Pippa. Aunque puede que no sea 100% perfecto, eso se debe principalmente a mi pobre rigging :) 
Al menos sabemos que estos pasos funcionan y producen un buen resultado. Si tienes cualquier problema, avísame y actualizaré esta página con más información.
Si tienes sugerencias, hazmelo saber, sé que necesito mejorar un poco el formato de la página, por ejemplo.

[Mod Pipkin Pippa](https://www.nexusmods.com/palworld/mods/91)


# Ayuda Extra
Para más ayuda, ve aquí:
[Servidor de Discord de la Comunidad de Modding de Palworld](https://discord.gg/qHTZNcvYsv)


# Créditos
[LocalCC - Palworld Modding Kit](https://github.com/localcc)

Un enorme agradecimiento a NorskPL en el [Servidor de Discord de la Comunidad de Modding de Palworld](https://discord.gg/qHTZNcvYsv)

Las imágenes son de NorskPL en el [Servidor de Discord de la Comunidad de Modding de Palworld](https://discord.gg/qHTZNcvYsv)

[FModel](https://fmodel.app)

[UnrealPak](https://github.com/allcoolthingsatoneplace/UnrealPakTool)

[Unreal Engine](https://www.unrealengine.com/en-US)
