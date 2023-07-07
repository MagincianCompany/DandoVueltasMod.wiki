_Esta versión es una versión experimental y puede recibir bastantes cambios en un futuro_

# Pasos a seguir
- ## Configuración del Proyecto
- ### Estructura del mod
Para DandoVueltas, los mods tienen que tener una estructura en específico: 
Los mods son archivos comprimidos zip cuyo nombre corresponde con el del Tag del mod. En la raiz del zip debe haber un archivo dll (compilación del mod)
y luego debe haber una carpeta con el mismo nombre que el zip, es decir, con el Tag del mod, es en esta carpeta donde deben estar los recursos que no son código, como pueden ser las imágenes.

El primer paso a realizar será clonar o descargar este repositorio, que tendrá un proyecto de visual studio.

Una vez hecho esto, se deben realizar los siguientes cambios en la clase yourmod.cs
- cambiar el nombre tanto de la clase como del archivo.
- asegurarse que la clase no está dentro de un namespace.
- rellenar el siguiente código:
```cs
public class yourmod: DV.Modding.Mod
{
    public override string Name => "Nombre de tu mod"

    public override string Description => "Descripción de tu mod"

    public override List<Mod> Dependences => new List<Mod>();

    public override string Tag => "Tag de tu mod"
    public override Dictionary<string, ModImagen> Images => new Dictionary<string, ModImagen> 
    { 
        {"TAGIMAGEN1",new ModImagen("nombre de la imagen1", "descripción de la imagen1", "TAGIMAGEN1", "Ruta de la imagen1 dentro del zip")} 
        {"TAGIMAGEN2",new ModImagen("nombre de la imagen2", "descripción de la imagen2", "TAGIMAGEN2", "Ruta de la imagen2 dentro del zip")} 
    }
    
    public override void Load()
    { 
        // Funcion para ejecutar cuando se cargue el mod
    }

    public override void Unload()
    { 
        // Funcion para ejecutar cuando se cierre el mod
    }
}
```
# Utilidad
