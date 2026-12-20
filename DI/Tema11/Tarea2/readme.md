# Tema 11. Distribución de aplicaciones

**Tarea 2: "Empaquetado nativo moderno con `jpackage` y distribución profesional".**

## 1. Introducción y actualización teórica

En la **Tarea 1** (y en los apuntes del Tema 11) hemos visto el flujo clásico de distribución en Java: exportar un `.jar` desde Eclipse, envolverlo con herramientas externas como `Launch4j` y crear un asistente con `Inno Setup`.

Sin embargo, este enfoque tiene **dos problemas graves en la industria actual**:

1. **Dependencia del JRE:** Si el cliente final no tiene instalada exactamente la versión de Java que usaste para programar, la aplicación no arrancará o dará error. Hoy en día **ningún usuario instala Java manualmente** para abrir un programa.
2. **Herramientas fragmentadas:** Depender de programas de terceros (como `Launch4j`) obliga a mantener configuraciones manuales y no funciona de forma nativa en otros sistemas operativos como macOS.



### ¿Cómo se distribuye el software hoy en día?

Para cerrar esta unidad con estándares actuales, debemos actualizar cuatro conceptos clave respecto al temario:

| Concepto en los apuntes | Estándar actual en la industria | ¿Por qué ha cambiado? |
| --- | --- | --- |
| **Exportar JAR + JRE externo**

 | **Runtime autocontenido (`jlink` + `jpackage`)** | Desde **Java 14**, el propio JDK incluye `jpackage`. Esta herramienta empaqueta tu código junto con una **versión recortada y privada de Java**. El usuario instala tu app y funciona aunque no tenga Java en su ordenador. |
| **Launch4j + Inno Setup**

 | **Instaladores nativos directos (`.msi`, `.exe`, `.dmg`)** | `jpackage` genera directamente un instalador nativo del sistema operativo (con icono, licencia, rutas de instalación y desinstalador en el Panel de Control) sin necesitar software intermedio. |
| **Gestores clásicos (`apt:` web, `checkinstall`)**

 | **Gestores modernos y formatos aislados** | En **Windows**, hoy se usa **MSIX** y gestores por consola como **Winget** (`winget install`). En **Linux** (ámbito teórico), además de `.deb` y `.rpm`, triunfan los paquetes universales autocontenidos como **AppImage**, **Flatpak** y **Snap**, así como **Docker** para entornos servidor.

 |
| **Compilación manual en el PC del programador** | **CI/CD (Integración y Despliegue Continuo)** | En entornos profesionales (ámbito teórico), los instaladores no se generan en el equipo local del desarrollador, sino automáticamente en la nube (mediante **GitHub Actions** o **GitLab CI**) cada vez que se publica una nueva versión (`Release`), firmando el código mediante certificados almacenados como secretos. |

---

## 2. Objetivos de aprendizaje

Al finalizar esta práctica guiada, serás capaz de:

* Comprender la arquitectura de una **aplicación autocontenida** (código + recursos + *runtime* de Java integrado).
* Preparar un proyecto Java con recursos gráficos y generar su artefacto base (`.jar`).
* Utilizar la herramienta oficial del JDK **`jpackage`** desde la terminal para construir un **instalador nativo profesional** (`.exe` o `.msi` en Windows / `.dmg` en macOS) con icono personalizado y licencia de uso.
* Generar un certificado autofirmado moderno (**PKCS12**) y firmar digitalmente tu aplicación con `jarsigner`.

---

## 3. Fase 1: Preparación del entorno y requisitos

Antes de empezar a empaquetar, necesitamos comprobar que nuestra terminal reconoce las herramientas del JDK y preparar los recursos visuales.

### Paso 1.1: Verificar `jpackage` en la terminal

Abre una terminal (**PowerShell** en Windows o **Terminal** en macOS) y ejecuta:

```bash
jpackage --version

```

* **Resultado esperado:** Debe aparecer un número de versión igual o superior a `17` o `21` (por ejemplo, `21.0.2`).
* **Si da error ("no se reconoce el comando"):** Significa que la carpeta `bin` de tu JDK no está en la variable de entorno `PATH` (o estás usando un Java antiguo como Java 8 o 11). Revisa la ruta donde tienes instalado tu JDK moderno (ej. `C:\Program Files\Java\jdk-21\bin`) y añádelo al `PATH` del sistema.



### Paso 1.2: Requisitos adicionales según tu Sistema Operativo

`jpackage` utiliza los motores nativos de cada sistema operativo para construir el instalador final:

* **Si estás en Windows:** Necesitas tener instalado **WiX Toolset** (v3.11 o superior), que es el motor gratuito de Microsoft que usa `jpackage` por debajo para crear archivos `.exe` e `.msi`.
1. Descarga `wix311.exe` (o `wix314.exe`) desde el repositorio oficial de WiX en GitHub (`wixtoolset/wix3/releases`).
2. Instálalo y **añade su carpeta `bin`** (normalmente `C:\Program Files (x86)\WiX Toolset v3.11\bin`) a la variable de entorno `PATH` de Windows.
3. Abre una nueva terminal y verifica escribiendo `candle -?` (si muestra ayuda, está listo).


* **Si estás en macOS:** No necesitas instalar nada extra. El propio sistema operativo ya incluye las herramientas nativas (`hdiutil` y `pkgbuild`) para generar instaladores `.dmg` y `.pkg`.

---

## 4. Fase 2: Desarrollo de la aplicación y generación del JAR base

Vamos a construir una aplicación de escritorio llamada **"GestorTareas Pro v2.0"** con interfaz Swing, un icono personalizado y un archivo de licencia real.

### Paso 2.1: Creación del proyecto en Eclipse

1. Crea un nuevo Proyecto Java en Eclipse llamado `GestorTareasPro`.
*(Nota: Cuando Eclipse te pregunte si quieres crear `module-info.java`, pulsa **Don't Create** para simplificar el empaquetado).*
2. Dentro de `src`, crea una carpeta llamada `recursos`.
3. Guarda dentro de `src/recursos` una imagen PNG cuadrada (por ejemplo, un icono de un reloj o lista de tareas) con el nombre `icono.png`.

### Paso 2.2: Código de la interfaz (`AppTareas.java`)

Crea la clase `AppTareas.java` dentro de `src` con el siguiente código:

```java
import javax.swing.*;
import javax.swing.border.EmptyBorder;
import java.awt.*;
import java.net.URL;

public class AppTareas extends JFrame {

    private DefaultListModel<String> modeloLista;
    private JTextField txtNuevaTarea;

    public AppTareas() {
        setTitle("GestorTareas Pro v2.0");
        setSize(480, 360);
        setDefaultCloseOperation(EXIT_ON_CLOSE);
        setLocationRelativeTo(null);

        // 1. Cargar icono interno desde el JAR
        URL iconURL = getClass().getResource("/recursos/icono.png");
        if (iconURL != null) {
            setIconImage(new ImageIcon(iconURL).getImage());
        }

        JPanel panelPrincipal = new JPanel(new BorderLayout(10, 10));
        panelPrincipal.setBorder(new EmptyBorder(15, 15, 15, 15));
        setContentPane(panelPrincipal);

        // 2. Cabecera informativa del entorno empaquetado
        String infoRuntime = "Ejecutando con Java embebido: " + System.getProperty("java.version")
                + " | SO: " + System.getProperty("os.name");
        JLabel lblHeader = new JLabel(infoRuntime);
        lblHeader.setFont(new Font("SansSerif", Font.ITALIC, 11));
        lblHeader.setForeground(Color.DARK_GRAY);
        panelPrincipal.add(lblHeader, BorderLayout.NORTH);

        // 3. Lista central de tareas
        modeloLista = new DefaultListModel<>();
        modeloLista.addElement("✔ Configurar entorno moderno con JDK");
        modeloLista.addElement("⬜ Generar instalador nativo con jpackage");
        JList<String> listaTareas = new JList<>(modeloLista);
        listaTareas.setFont(new Font("SansSerif", Font.PLAIN, 14));
        panelPrincipal.add(new JScrollPane(listaTareas), BorderLayout.CENTER);

        // 4. Panel inferior para añadir tareas
        JPanel panelInferior = new JPanel(new BorderLayout(5, 5));
        txtNuevaTarea = new JTextField();
        JButton btnAgregar = new JButton("Añadir Tarea");

        btnAgregar.addActionListener(e -> {
            String texto = txtNuevaTarea.getText().trim();
            if (!texto.isEmpty()) {
                modeloLista.addElement("⬜ " + texto);
                txtNuevaTarea.setText("");
            }
        });

        panelInferior.add(txtNuevaTarea, BorderLayout.CENTER);
        panelInferior.add(btnAgregar, BorderLayout.EAST);
        panelPrincipal.add(panelInferior, BorderLayout.SOUTH);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new AppTareas().setVisible(true));
    }
}

```

### Paso 2.3: Preparar el directorio de empaquetado (`Distribucion_Moderna`)

En tu escritorio, crea una carpeta limpia llamada `Distribucion_Moderna` y, dentro de ella, dos subcarpetas:

* `entrada/` (aquí pondremos los archivos que necesita `jpackage` para construir).
* `salida/` (aquí aparecerá el instalador final).

Ahora exporta el proyecto desde Eclipse:

1. Clic derecho sobre `GestorTareasPro` > **Export** > **Java** > **Runnable JAR file**.
2. **Launch configuration:** Selecciona `AppTareas - GestorTareasPro`.
3. **Export destination:** Selecciona la carpeta `entrada` que acabas de crear y llámalo `GestorTareas.jar`.
4. **Library handling:** Marca *Extract required libraries into generated JAR*. Pulsa **Finish**.

### Paso 2.4: Añadir licencia e icono nativo en `entrada/`

Para que nuestro instalador sea profesional (como vimos en el apartado 8 del temario sobre interacción con el usuario), vamos a preparar dos archivos más dentro de `Distribucion_Moderna/entrada/`:

1. **Archivo de licencia (`licencia.txt`):** Crea un archivo de texto plano llamado `licencia.txt` con el siguiente contenido:
```text
ACUERDO DE LICENCIA DE USUARIO FINAL (EULA) - GestorTareas Pro v2.0
Este software se distribuye con fines educativos para el módulo de Desarrollo de Interfaces.
Al pulsar "Aceptar", el usuario consiente la instalación en su equipo local.

```


2. **Icono del instalador:**
* **En Windows:** Convierte tu `icono.png` a formato `.ico` (puedes usar cualquier conversor web gratuito) y guárdalo en `entrada/` como `app.ico`.
* **En macOS:** Convierte tu `icono.png` a formato `.icns` y guárdalo en `entrada/` como `app.icns`.



---

## 5. Fase 3: Firma digital del artefacto (Estándar PKCS12)

Antes de empaquetar el `.jar` dentro del instalador nativo, vamos a firmarlo digitalmente. A diferencia de los antiguos almacenes `.jks` de los apuntes, hoy el estándar internacional es **PKCS12** (`.p12`).

1. Abre la terminal dentro de la carpeta `Distribucion_Moderna/entrada/`.
2. **Genera tu certificado digital de desarrollador:**
```bash
keytool -genkeypair -alias certificadoDev -keyalg RSA -keysize 2048 -storetype PKCS12 -keystore almacen.p12 -validity 365

```


*(Introduce una contraseña fácil de recordar, por ejemplo `123456`, y rellena tu nombre y ciudad).*
3. **Firma el archivo JAR:**
```bash
jarsigner -keystore almacen.p12 -storepass 123456 GestorTareas.jar certificadoDev

```


4. **Verifica la firma:**
```bash
jarsigner -verify -verbose GestorTareas.jar

```


*Deberás ver el mensaje `jar verified.`*
5. **IMPORTANTE:** Borra (o mueve fuera de `entrada/`) el archivo `almacen.p12` antes de pasar a la siguiente fase. ¡Nunca se debe distribuir la clave privada dentro de la carpeta de entrada del instalador!

---

## 6. Fase 4: Creación del instalador nativo con `jpackage`

Ahora sustituiremos todo el trabajo manual de `Launch4j` e `Inno Setup` por un único comando automatizado.

Abre la terminal en la carpeta raíz `Distribucion_Moderna` y ejecuta el comando correspondiente a tu sistema operativo:

**Opción A: Estoy en Windows (Generar instalador `.exe`)**

```bash
jpackage --type exe ^
  --input entrada ^
  --dest salida ^
  --name "GestorTareas Pro" ^
  --main-jar GestorTareas.jar ^
  --main-class AppTareas ^
  --app-version 2.0.0 ^
  --vendor "Desarrollo de Interfaces" ^
  --icon entrada/app.ico ^
  --license-file entrada/licencia.txt ^
  --win-dir-chooser ^
  --win-menu ^
  --win-shortcut

```

**Opción B: Estoy en macOS (Generar instalador `.dmg`)**

```bash
jpackage --type dmg \
  --input entrada \
  --dest salida \
  --name "GestorTareas Pro" \
  --main-jar GestorTareas.jar \
  --main-class AppTareas \
  --app-version 2.0.0 \
  --vendor "Desarrollo de Interfaces" \
  --icon entrada/app.icns \
  --license-file entrada/licencia.txt

```

### ¿Qué hace exactamente cada parámetro?

* `--type exe` (o `dmg`): Indica el formato de instalador nativo a construir.
* `--input` / `--dest`: Define qué carpeta empaquetar y dónde dejar el resultado.
* `--license-file`: Muestra automáticamente una pantalla de aceptación de licencia antes de instalar.


* `--win-dir-chooser`, `--win-menu`, `--win-shortcut`: Habilita en Windows la elección de carpeta de destino, la entrada en el Menú Inicio y el acceso directo en el Escritorio (sin necesidad de programar ningún *script* en Inno Setup).



### Prueba final de instalación

1. Entra en la carpeta `salida/`. Verás que se ha generado `GestorTareas Pro-2.0.0.exe` (o `.dmg`). Fíjate en que ocupa alrededor de **45-60 MB**: eso es porque **lleva incrustada su propia máquina virtual de Java**.
2. Haz doble clic sobre el instalador, acepta la licencia y completa la instalación.
3. Abre la aplicación desde el **Acceso Directo del Escritorio** (o desde Aplicaciones en Mac) y comprueba la línea superior de la ventana: verás que se ejecuta usando su propio *runtime* privado.
4. *(Opcional)* Ve a **Configuración > Aplicaciones instaladas** en Windows y comprueba que tu programa aparece registrado oficialmente con su icono, versión y opción de desinstalación limpia.

---

## 7. Documentación a entregar

Genera un documento PDF titulado `Apellido_Nombre_Tarea2_DistribucionModerna.pdf` que incluya estas **5 evidencias**:

1. **Evidencia de firma PKCS12:** Captura de la terminal mostrando la ejecución de `jarsigner -verify` con el resultado `jar verified`.
2. **Evidencia de construcción con `jpackage`:** Captura de la terminal ejecutando el comando `jpackage` completo sin errores y mostrando la carpeta `salida/` con el instalador generado y su tamaño en megabytes.
3. **Evidencia del asistente nativo:** Captura de pantalla del instalador ejecutándose donde se muestre la **pantalla de aceptación de licencia (`licencia.txt`)**.
4. **Evidencia de aplicación instalada:** Captura de pantalla de la aplicación abierta desde el acceso directo instalado (no desde Eclipse) junto con la entrada registrada en **Aplicaciones instaladas / Panel de Control** (o carpeta Aplicaciones en macOS).
5. **Pregunta de reflexión profesional:**
* Explica por qué el instalador generado con `jpackage` ocupa unos 50 MB mientras que el archivo `GestorTareas.jar` original apenas ocupaba unos pocos kilobytes, y qué ventaja supone esto para el cliente final.
* Si en una empresa trabajaran 5 programadores subiendo cambios diarios al repositorio, ¿por qué sería un error seguir ejecutando el comando `jpackage` de forma manual en sus ordenadores personales y qué solución teórica de las vistas en la introducción lo resolvería?



## 8. Entrega

Sube a la plataforma **únicamente el archivo PDF** con las capturas y respuestas.