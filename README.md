# Tauro Server

Servidor para conectar varios equipos que utilizan **Kardex Tauro** a una misma base de datos a través de una red local (LAN), sin necesidad de compartir carpetas de Windows.

Incluye un servidor MCP que permite conectar agentes de inteligencia artificial con la información del inventario.

## Características

- Servidor HTTP para conectar varios equipos a una misma base de datos SQLite.
- No requiere compartir carpetas ni unidades de red.
- Se ejecuta como servicio de Windows y arranca automáticamente.
- Servidor MCP para conectar agentes de inteligencia artificial.
- Programa nativo desarrollado en Lazarus / Free Pascal.

## Instalación y configuración

Para conectar varios computadores dentro de una red local LAN, es necesario instalar **Tauro Server** en el equipo que alojará la base de datos.

Todos los computadores deben estar conectados a la misma red local.

Una vez instalado, Tauro Server se ejecuta como servicio de Windows y arranca automáticamente con el sistema.

### 1. Abrir Tauro Server

Después de instalar el programa, debemos configurarlo. Este procedimiento se realiza una sola vez.

Tauro Server se muestra junto al reloj de Windows. Si no aparece, vaya al menú Inicio, busque **TauroServer** y ejecútelo.

Al abrir el programa, veremos una pantalla como esta:

![Ventana de configuración de Tauro Server](images/tauroserver-es.png)

### 2. Seleccionar la base de datos

Debemos indicarle a Tauro Server dónde se encuentra la base de datos de Kardex Tauro.

Si no conoce su ubicación, abra Kardex Tauro y vaya a **Configuración**. Haga clic en el botón **Ver carpeta de datos**.

Se recomienda copiar o mover previamente la base de datos a una carpeta sencilla, directamente en el disco C:. Por ejemplo:

`C:\Datos_Tauro\Tauro.db`

A continuación, utilice el botón **Buscar** de Tauro Server para seleccionar el archivo de la base de datos.

### 3. Configurar la contraseña

![Ventana conexión de Kardex Tauro](images/web-conex-es.png)

Tauro Server permite establecer una contraseña para las conexiones.

Si modifica la contraseña, deberá ingresar la misma en todos los programas Kardex Tauro que se conecten al servidor.

En Kardex Tauro, vaya a:

**Configuración → Datos**

La contraseña debe coincidir exactamente en Tauro Server y en cada equipo cliente.

### 4. Configurar los equipos clientes

En la parte inferior de la ventana de Tauro Server se muestra la dirección IP del servidor, terminada en `/proxy`.

Esta dirección debe ingresarse en la configuración de datos de cada instalación de Kardex Tauro que vaya a utilizar la base de datos compartida.

Por ejemplo:

`http://192.168.1.100:8080/proxy`

La dirección anterior es solo ilustrativa. Debe utilizar la dirección IP y el puerto que muestre su propio Tauro Server.

No es necesario compartir la carpeta donde se encuentra la base de datos. Los equipos clientes acceden a ella mediante Tauro Server.

## Conectar sedes ubicadas en diferentes ciudades mediante Cloudflare Tunnel

**Tauro Server también puede utilizarse para conectar instalaciones de Kardex Tauro ubicadas en diferentes ciudades mediante un túnel de Cloudflare.** Esto permite que los equipos remotos se comuniquen con el servidor sin tener que abrir puertos entrantes en el router de la sede donde está alojada la base de datos. Para configurarlo, se necesita preparar Cloudflare Tunnel y disponer de un nombre de host o dominio configurado para el servicio. Una vez establecido el túnel, los equipos remotos deberán utilizar la dirección de conexión correspondiente, configurada para llegar al endpoint `/proxy` de Tauro Server. La configuración de Cloudflare y la protección del acceso deben realizarse por separado; no basta con activar Tauro Server para habilitar automáticamente la conexión por Internet.

## Conexión con agentes de inteligencia artificial (MCP)

Tauro Server incluye un servidor MCP que permite conectar agentes de inteligencia artificial con la información de Kardex Tauro.

Entre los agentes y aplicaciones compatibles que pueden utilizar MCP se encuentran Claude, ChatGPT, Hermes y otros clientes compatibles con este protocolo, como Antigravity.

La dirección de conexión del servidor MCP es la misma que la del proxy, pero reemplazando `/proxy` por `/mcp`.

Por ejemplo:

- **Proxy:** `http://192.168.1.100:8080/proxy`
- **MCP:** `http://192.168.1.100:8080/mcp`

Las posibilidades de conexión dependen del cliente MCP utilizado y de su configuración.

## Requisitos

- Sistema operativo Windows.
- Red local LAN para conectar varios equipos.
- Kardex Tauro instalado en los equipos clientes.
- Una base de datos de Kardex Tauro accesible desde el equipo que ejecuta Tauro Server.

## Código fuente

Tauro Server está desarrollado en Lazarus / Free Pascal. El código fuente puede consultarse en este repositorio.

El programa está diseñado actualmente para Windows. Al estar desarrollado en Lazarus / Free Pascal, podría ser posible recompilarlo para Linux, aunque sería necesario realizar las adaptaciones y pruebas correspondientes.

## Importante

La dirección IP utilizada por los equipos clientes debe corresponder al equipo donde se ejecuta Tauro Server. Se recomienda mantener una dirección IP estable dentro de la red local.

El acceso desde otras redes o a través de Internet requiere una configuración adicional y medidas de seguridad apropiadas.

Más información sobre el programa de inventarios Kardex Tauro:

https://kardex-tauro.muisca.co/
