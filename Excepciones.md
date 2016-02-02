Tambien se le puede llamar sistema de tratamiento de errores.es un evento que ocurre durante la ejecucion del programa En java cuando ocurre un error en un metodo se lanza un objeto "throwable".
hay dos formas  de tratar con erroes:capturarlos y lanzarlos
-TRY
el codigo que puede generar el error se coloca en el bloque de try
try 
{//codigo que puede generar la excepcion
}

-CATCH
Esto significa que cuando se produce un error Java genera un objeto de tipo Exception con la información sobre el error y este  se captura en un bloque catch.
catch(exception e)
{//codigo para tratar el error

}

-FINALLY
Es un bloque donde podremos definir un conjunto de instrucciones necesarias tanto si se produce error o excepción O NO no y que por tanto se ejecuta siempre.

 /* Ejemplo Gestión de Excepciones Java aprenderaprogramar.com */

public class Programa {

    public static void main (String [] args)     {

        try {

            System.out.println("Intentamos ejecutar el bloque de instrucciones:");

            System.out.println("Instrucción 1.");

            int n = Integer.parseInt("M"); //error forzado en tiempo de ejecución.

            System.out.println("Instrucción 2.");

            System.out.println("Instrucción 3, etc.");

        }

        catch (Exception e) {

            System.out.println("Instrucciones a ejecutar cuando se produce un error");
            System.out.println("Se ha producido un error " + e );

        }

        finally {

            System.out.println("Instrucciones a ejecutar finalmente tanto si se producen errores como si no.");

        }

    }
}