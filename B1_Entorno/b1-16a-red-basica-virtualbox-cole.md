# b1-16a-red-basica-virtualbox-cole

- **Alumno:** Dodanis Gonzalez
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** Fase 16a
- **Fecha de inicio:** 6/12/2026
- **Fecha de entrega:** 7/12/2026

---

# B1.16a – Red básica entre dos Windows 11

## 🎯 Qué se pedía

El objetivo era crear una red básica entre dos máquinas virtuales con Windows 11, una como cliente y otra como servidor. También había que configurar la conexión de red, comprobar la comunicación entre ambos equipos y revisar diferentes configuraciones del sistema.

## ⌨️ Comandos y pasos importantes

- `hostname` — muestra el nombre del equipo.
    
- `whoami /all` — muestra información del usuario, grupos y permisos.
    
- `ipconfig` — muestra la configuración de red y las direcciones IP.
    
- `ipconfig /all` — muestra información detallada de los adaptadores de red.
    
- `ping` — permite comprobar si existe comunicación entre dos equipos.
    
- `ipconfig /release` — libera la dirección IP asignada.
    
- `ipconfig /renew` — solicita una nueva dirección IP.
    

## 🛠️ Qué he hecho

1. He trabajado con dos máquinas virtuales de Windows 11 utilizando VirtualBox.
    
2. He configurado los equipos, identificando cuál era el cliente y cuál el servidor.
    
3. He comprobado los nombres de los equipos mediante CMD.
    
4. He consultado la información de los usuarios y sus permisos.
    
5. He revisado la configuración de red y las direcciones IP.
    
6. He comprobado la configuración del Firewall de Windows Defender.
    
7. He trabajado con las reglas de entrada del firewall para permitir comunicaciones.
    
8. He realizado comprobaciones de la conexión entre los equipos.
    

## 🚩 Qué me ha fallado y cómo lo he resuelto

No he identificado ningún mensaje de error literal en los vídeos. Se revisó la configuración de red y del firewall para comprobar que los equipos pudieran comunicarse correctamente.

## 🤔 Respuestas a las preguntas

**1. ¿Por qué Windows 11 exige EFI y TPM, y qué pasaría si no los activas?**

Porque son requisitos de seguridad de Windows 11. EFI permite iniciar el sistema de forma más segura y TPM protege información y claves de seguridad. Si no los activas, la instalación puede indicar que el equipo no cumple los requisitos y no dejarte continuar normalmente.

**2. ¿Por qué se instala Windows con el cable desconectado? ¿Qué te ahorras?**

Para evitar que Windows descargue actualizaciones o instale configuraciones automáticamente durante la instalación. Así ahorramos tiempo y evitamos pasos innecesarios, como crear o configurar una cuenta online.

**3. Explica con tus palabras los cinco datos de red, con el ejemplo de tu tabla.**

- **Dirección IP:** identifica al equipo dentro de la red.
    
- **Máscara de subred:** indica qué parte de la dirección pertenece a la red y cuál al equipo.
    
- **Puerta de enlace:** permite comunicarse con otras redes.
    
- **Servidor DNS:** traduce los nombres de las páginas web a direcciones IP.
    
- **Servidor DHCP:** es el equipo que asigna automáticamente las direcciones IP.
    

**4. ¿Por qué la puerta de enlace es la .1 en esta red?**

Porque normalmente se reserva la primera dirección útil de la red para el router o dispositivo que hace de puerta de enlace. En este caso se utiliza la dirección terminada en `.1`.

**5. Has clonado una máquina en vez de instalar dos veces. ¿Qué comprobación lo detecta, y qué fallará después?**

Se puede detectar comprobando el SID de los equipos. Si los dos tienen el mismo identificador, significa que se ha clonado sin generar una identidad nueva. Esto puede provocar problemas de identificación y administración en la red.

**6. ¿Por qué el ping falla la primera vez, si las dos máquinas están bien conectadas?**

Porque el Firewall de Windows puede bloquear las solicitudes de ping (ICMP). Hay que habilitar la regla de entrada correspondiente para permitir que los equipos respondan.

**7. ¿Qué cambia en la tarjeta del servidor después del Paso 8? Mira las líneas «DHCP habilitado» y «Servidor DHCP».**

El servidor pasa a tener una configuración IP manual. Por eso, en su tarjeta aparece DHCP habilitado como «No» y no necesita que otro servidor DHCP le asigne una dirección.

**8. ¿Por qué el servidor lleva IP fija y el cliente no?**

Porque el servidor necesita mantener siempre la misma dirección IP para que los demás equipos puedan encontrarlo. El cliente puede recibir una dirección automáticamente mediante DHCP.

**9. En una empresa, ¿qué equipos llevarían IP fija y cuáles DHCP? Explícalo con el caso de la gestoría.**

En una gestoría utilizaríamos IP fija para el servidor, las impresoras de red y el router, porque necesitan tener direcciones conocidas y estables.

Los ordenadores de los trabajadores y los portátiles utilizarían DHCP, porque así reciben automáticamente una dirección IP sin tener que configurarla manualmente.

## 🔗 Enlaces

- **Vídeo de esta fase:** https://youtu.be/lmEgZ9KeELQ , https://youtu.be/TMyCpNiAFuY , https://youtu.be/B5aj0e7L3U8
    
- **Playlist:** https://www.youtube.com/playlist?list=PLTeMIL-VRJuA
    

## 💭 Dudas / a repasar

- Repasar cómo configurar correctamente las direcciones IP.
    
- Entender mejor cómo funcionan las reglas de entrada y salida del Firewall.
    
- Practicar los comandos de CMD relacionados con las redes.
    
- Comprender mejor la diferencia entre cliente y servidor.