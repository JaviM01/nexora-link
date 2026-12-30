<img src="icono.png" width="96" alt="Nexora Link logo">

# Nexora Link

**English** | [Español](#español)

Share a folder from your Windows PC with [Muse](https://muse.ai), Meta's AI agent, so it downloads everything in one go. No uploading files one by one, and no account.

**[Download nexora-link-setup.exe](https://github.com/JaviM01/nexora-link/releases/latest/download/nexora-link-setup.exe)** (under 1 MB, for 64-bit Windows 10 and 11)

![Nexora Link](link-en.png)

- **The whole folder at once,** subfolders included.
- **You choose what to share:** untick any file you don't want downloaded.
- **Only what's new:** save more files in the folder, tell Muse "get the new ones", and it skips what it already has.
- **Picks up where it left off** if the download is interrupted.
- **Files still being saved wait** until they're finished.
- **Read-only:** nobody can change or delete anything in your folder.
- **Light:** around 10 MB of memory. English and Spanish. Updates itself. Written in Rust, with no browser inside.

### Getting started

1. Open Nexora Link and drag in the folder you want to share.
2. Click **Open link**, then **Copy message for Muse**.
3. Paste the message into your Muse chat and send it. Keep the window open and your PC on until it's done.

### Good to know

- Each link lasts one hour. If it expires, open another one and paste the new message.
- **Anyone who has the link can download the files in that folder.** Paste it only into Muse, and close the link when it's done.
- Muse doesn't watch the folder by itself: you have to ask it for the new files.
- It uses the OpenSSH client that comes with Windows.

### If Windows shows a warning when installing

You may see "Windows protected your PC", because the app does not have a paid certificate. Click **More info**, then **Run anyway**.

### What data it sends

No telemetry and no account. While a link is open, your files travel from your PC to whoever has it through [Pinggy](https://pinggy.io), an outside service with its own [terms](https://pinggy.io/terms_of_service/) and [privacy policy](https://pinggy.io/privacy_policy/). Pinggy could technically see that traffic, and the link's address includes your connection's public IP, so don't use it for confidential files. Nexora Link also connects to GitHub, once a day at most, to check for a new version.

Nexora Link is an independent app. It isn't affiliated with Meta or Pinggy.

---

## Español

Comparte una carpeta de tu PC con [Muse](https://muse.ai), el agente de IA de Meta, para que se la descargue entera. Sin subir los archivos uno a uno y sin cuentas.

**[Descargar nexora-link-setup.exe](https://github.com/JaviM01/nexora-link/releases/latest/download/nexora-link-setup.exe)** (menos de 1 MB, para Windows 10 y 11 de 64 bits)

![Nexora Link](link-es.png)

- **La carpeta entera de una vez,** con sus subcarpetas.
- **Tú eliges qué se comparte:** desmarca los archivos que no quieras que se descarguen.
- **Solo lo nuevo:** guarda más archivos en la carpeta, dile a Muse «baja los nuevos» y se salta los que ya tiene.
- **Sigue donde estaba** si la descarga se corta.
- **Los archivos a medio guardar esperan** hasta estar terminados.
- **Solo lectura:** nadie puede cambiar ni borrar nada de tu carpeta.
- **Ligera:** unos 10 MB de memoria. En español y en inglés. Se actualiza sola. Escrita en Rust, sin navegador dentro.

### Para empezar

1. Abre Nexora Link y arrastra la carpeta que quieras compartir.
2. Pulsa **Abrir enlace** y luego **Copiar mensaje para Muse**.
3. Pega el mensaje en el chat de Muse y envíalo. Deja la ventana abierta y el PC encendido hasta que termine.

### Conviene saber

- Cada enlace dura una hora. Si caduca, abre otro y pega el mensaje nuevo.
- **Quien tenga el enlace puede descargar los archivos de esa carpeta.** Pégalo solo en Muse y ciérralo cuando termine.
- Muse no vigila la carpeta por su cuenta: tienes que pedirle los archivos nuevos.
- Usa el cliente OpenSSH que trae Windows.

### Si Windows muestra un aviso al instalar

Puede salir «Windows protegió su PC», porque la aplicación no tiene un certificado de pago. Pulsa **Más información** y luego **Ejecutar de todas formas**.

### Qué datos envía

Ni telemetría ni cuentas. Mientras hay un enlace abierto, tus archivos viajan desde tu PC hasta quien lo tenga a través de [Pinggy](https://pinggy.io), un servicio externo con sus propias [condiciones](https://pinggy.io/terms_of_service/) y [política de privacidad](https://pinggy.io/privacy_policy/). Pinggy podría ver técnicamente ese tráfico y la dirección del enlace lleva la IP pública de tu conexión, así que no lo uses para archivos confidenciales. Nexora Link también se conecta a GitHub, como mucho una vez al día, para mirar si hay versión nueva.

Nexora Link es una aplicación independiente. No está afiliada a Meta ni a Pinggy.
