# RSRC — Red Simbiótica de Recursos Compartidos

**Whitepaper técnico**

---

## Resumen

RSRC propone un protocolo nuevo para la red descentralizada. La comunicación en tiempo real — voz, video, chat, transferencia de archivos, presencia compartida, streaming entre pares — es la primera aplicación; la ambición de fondo es definir una capa de protocolo sobre la cual cualquier tipo de aplicación pueda construirse sin depender de un intermediario corporativo.

El diseño se organiza en **cinco capas independientes y composables**: protocolo, nodo, libretas, GUIs y usuario. Cada capa tiene una sola responsabilidad, y ninguna intenta ejercer las funciones de otra. La red crece en capacidad a medida que más participantes se unen, en lugar de degradarse bajo carga, y ningún punto del sistema concentra autoridad estructural.

Este documento describe el modelo conceptual completo, sus mecanismos técnicos centrales, su modelo de amenaza, y los problemas que el diseño todavía no resuelve.

---

## 1. Motivación

### 1.1 El estado actual

Cuando hablas en una plataforma como Discord, TeasmSpeak, Team, Zoom or Telegram, etc., la comunicación pasa por servidores que pertenecen a una empresa. Esa empresa observa quién eres, con quién hablas, cuándo, con qué frecuencia, desde dónde. Puede suspender tu cuenta, cambiar las reglas mañana, vender tus metadatos, ser obligada a entregar información a un gobierno, o simplemente desaparecer y llevarse contigo años de comunidad construida. Aun en los casos donde el contenido va cifrado de extremo a extremo, los metadatos — el grafo social, la frecuencia de uso, los patrones de actividad — quedan accesibles al operador. La red existe porque la empresa paga servidores; si deja de pagar, la red termina.

Las alternativas peer-to-peer clásicas tienen un problema distinto pero igualmente fatal: asumen que todos los nodos son simétricos. Si cincuenta personas entran a una sala, una malla P2P tradicional ahoga la conexión doméstica de cada participante intentando mantener cuarenta y nueve conexiones simultáneas. No tolera la heterogeneidad real de internet — móviles con batería limitada, conexiones residenciales detrás de NAT, ancho de banda asimétrico, latencias variables. Colapsa bajo carga real y por eso ningún proyecto P2P puro ha logrado escalar a las dimensiones de un servicio centralizado.

El problema, entonces, no es elegir entre centralización y P2P. Es construir algo que tome lo bueno de ambos sin heredar sus fallas: la robustez del modelo distribuido, sin la rigidez de la malla simétrica; la escalabilidad del modelo centralizado, sin la dependencia de un operador único.

### 1.2 Filosofía

RSRC se construye sobre cuatro principios que no son negociables.

**Descentralización absoluta**. No hay servidores propietarios, no hay autoridades centrales, no hay nombres de dominio que controlar o bloquear. La red existe en la medida en que sus participantes existen. Si todos se van, no queda nada — y eso está bien. La red no debe sobrevivir a su utilidad.

**Privacidad como ley estructural**. Cifrado de extremo a extremo por defecto, identidad criptográfica sin cuentas ni correos ni números de teléfono, cero telemetría comercial. La privacidad no se ofrece como característica opcional; es una propiedad del protocolo, no se puede desactivar sin romperlo.

**Cero censura estructural**. Ningún actor puede unilateralmente sacar a otro de la red. La moderación existe — es necesaria en cualquier red abierta de millones de personas — pero es opcional, suscribible y reversible. Quien modera lo hace porque otros eligen escucharlo, no porque tenga autoridad asignada.

**Simbiosis obligatoria**. Participar en la red implica aportar a ella. Cada usuario es simultáneamente cliente e infraestructura. Esto se hace por diseño en el protocolo y no es bypasseable salvo en condiciones específicas (móviles con batería crítica, conexiones limitadas) que la red detecta y respeta automáticamente.

### 1.3 Alcance: comunicación como primera aplicación

Este whitepaper describe RSRC enfocado en comunicación en tiempo real porque es la primera aplicación que el protocolo está diseñado para soportar. La voz humana es exigente: requiere latencia baja, tolerancia a pérdida de paquetes, y entrega ordenada en tiempo real. Si el protocolo funciona para voz en grupo a escala, funciona para casi cualquier otra cosa.

Pero la ambición de fondo es más grande. RSRC aspira a definir una capa de protocolo sobre la cual otras aplicaciones puedan construirse: almacenamiento distribuido, identidad descentralizada, redes sociales, herramientas colaborativas, cualquier cosa que hoy requiera un servidor central. La estructura del protocolo — las cinco capas que se describirán a continuación — está pensada para soportar este alcance. Las decisiones que se toman aquí no son tácticas para resolver "comunicación descentralizada"; son estratégicas para definir cómo debería funcionar la siguiente generación de protocolos de red.

Esto es un proyecto generacional. RSRC se compara mejor con la evolución de protocolos como TCP/IP, HTTP, SMTP, BitTorrent — todos los cuales tomaron años o décadas en madurar y siguen evolucionando — que con productos comerciales que aspiran a tracción inmediata. El objetivo es corrección y longevidad, no time-to-market.

---

## 2. Arquitectura: cinco capas

La idea central de RSRC es que **un protocolo nuevo no se diseña como un solo sistema monolítico sino como un conjunto de capas independientes que se componen**. Cada capa tiene una responsabilidad única; las capas no se mezclan; ninguna capa intenta ejercer las funciones de otra. Esta separación no es estética — es lo que permite que el sistema entero resista presión externa, evolucione gradualmente, y permanezca usable a lo largo de décadas.

```
┌──────────────────────────────────────────────────────────────┐
│  CAPA 5: USUARIO                  Autoridad final            │
│  Elige GUI, libretas, hashes. Posee su llave criptográfica.  │
├──────────────────────────────────────────────────────────────┤
│  CAPA 4: GUIs                     Política suave             │
│  Aplicaciones que consumen el protocolo, con sus reglas.     │
├──────────────────────────────────────────────────────────────┤
│  CAPA 3: LIBRETAS                 Reglas y reputación        │
│  Archivos firmados, suscribibles, viven donde sea.           │
├──────────────────────────────────────────────────────────────┤
│  CAPA 2: NODO                     Punto de encuentro         │
│  Un hash y nada más. Sin dueño después de la creación.       │
├──────────────────────────────────────────────────────────────┤
│  CAPA 1: PROTOCOLO                Mecánica pura              │
│  Hashes, llaves, transporte cifrado, telemetría adaptativa.  │
└──────────────────────────────────────────────────────────────┘
```

La **capa de Protocolo** es mecánica pura. Define los formatos de paquete, los algoritmos criptográficos, las reglas de transporte, los mecanismos de descubrimiento y enrutamiento adaptativo. No tiene opiniones ni reglas más allá de las matemáticas. Es agnóstica respecto a qué se transporta, quién lo transporta, y para qué.

La **capa de Nodo** es un punto de encuentro identificado por un hash criptográfico. No es un servidor, no es una sala, no es un canal. Es una abstracción: un espacio donde participantes pueden encontrarse y comunicarse. El nodo no tiene dueño después de su creación; mientras al menos un participante esté conectado al hash, el nodo existe; cuando todos se van, el hash queda válido pero dormido hasta que alguien vuelva.

La **capa de Libretas** describe reglas, reputaciones y políticas. Las libretas son archivos firmados que viven en cualquier parte — un repositorio Git, una URL pública, un sistema de archivos distribuido. No son propiedad del nodo; son objetos independientes que cualquiera puede publicar, suscribir, forkear o abandonar. La moderación, la confianza y la reputación emergen de la composición de libretas, no de autoridad asignada.

La **capa de GUIs** es donde viven las aplicaciones que la gente realmente usa. Cada GUI consume el protocolo, define su propia experiencia, sugiere sus propias libretas, impone sus propias políticas a sus propios usuarios. Una GUI puede curar, exigir, o dejar abierto — pero solo dentro de su ámbito, sobre su propia base de usuarios. La GUI nunca puede imponer reglas al protocolo ni a los usuarios de otras GUIs.

La **capa de Usuario** es la autoridad final. El usuario elige qué GUI usar, a qué libretas suscribirse, qué hashes visitar, cómo gestionar sus llaves criptográficas. Su libertad es estructural — está garantizada por el diseño del protocolo, no concedida por una capa superior.

Esta separación resuelve un problema que ha matado proyectos descentralizados anteriores: la pregunta de quién manda. La respuesta en RSRC es que **estructuralmente, nadie manda**. El protocolo no puede ser censurado porque no tiene operador. Una GUI puede ser presionada por un gobierno o un tribunal, pero perder una GUI no es perder la red — los usuarios migran a otras GUIs que hablan el mismo protocolo. Una libreta puede ser abandonada, pero sus suscriptores pueden forkearla o migrar. Los puntos de presión existen en la capa de aplicación, donde corresponde, y no se propagan hacia abajo.

Las próximas cinco secciones describen cada capa en detalle.

---

## 3. La capa de Protocolo

La capa de Protocolo es la base mecánica sobre la cual todo lo demás se construye. Es donde viven los formatos binarios, los algoritmos criptográficos, las reglas de transporte y los mecanismos de descubrimiento. No tiene política — solo matemáticas — y por eso es la más estable: cambios en esta capa requieren consenso amplio porque rompen compatibilidad para todo lo que está encima.

### 3.1 Identidad criptográfica

Cada nodo en RSRC genera un par de llaves criptográficas usando el esquema **Ed25519**. La llave pública es de 32 bytes; el hash de la llave pública (típicamente SHA-256 truncado) es el identificador del nodo, llamado `PeerID`. Este identificador es estable mientras la llave privada exista y nunca se haya comprometido.

No hay registro central. No hay correo, número de teléfono, autoridad emisora ni proceso de verificación. Cualquier dispositivo capaz de generar una llave Ed25519 puede tener una identidad RSRC. El costo computacional es despreciable; el costo social es cero.

El protocolo distingue dos modos de identidad:

- **Identidad efímera**: el par de llaves se genera en RAM al iniciar el daemon y muere cuando el proceso termina. No queda rastro en disco. Apropiada para sesiones casuales, anónimas, o de un solo uso.
- **Identidad persistente**: la llave privada se guarda en disco, cifrada con una passphrase del usuario. Sobrevive entre sesiones y acumula reputación verificable a lo largo del tiempo.

La elección entre los dos modos es del usuario y es transparente al resto de la red. Desde la perspectiva del transporte, una identidad efímera y una persistente son indistinguibles; la diferencia está en cuánto historial de comportamiento verificable acumula cada una.

### 3.2 Hashes y direccionamiento

Los nodos en RSRC se identifican exclusivamente por hashes criptográficos, no por nombres legibles. Cuando alguien crea un nodo, el sistema genera automáticamente un hash de 256 bits (típicamente derivado de una llave criptográfica fresca generada en ese momento). Ese hash es la dirección permanente del nodo.

Este diseño tiene tres propiedades importantes:

**No hay squatting de nombres**. Como no existe un registro de nombres legibles a nivel del protocolo, nadie puede reservar `fortnite` o `apple` antes que las marcas. Los nombres legibles, si existen, viven en la capa de GUI o en sistemas de descubrimiento externos al protocolo.

**Los hashes son aprueba de colisiones**. La probabilidad de que dos nodos generen el mismo hash de 256 bits es matemáticamente despreciable. No hay autoridad que mediar disputas porque no hay disputas posibles.

**El descubrimiento es responsabilidad de las capas superiores**. El protocolo no provee un directorio "este es el nodo oficial de X". Quien quiera promover un hash específico lo hace a través de una GUI, un enlace compartido, un código QR, una URL en un sitio web, una mención en redes, lo que sea. El hash es un dato que viaja por canales fuera del protocolo y se introduce en él cuando alguien decide visitarlo.

El formato de enlace estructurado para compartir hashes es algo de la forma `swarm://[hash_del_nodo]` para entrar al nodo entero, y `swarm://[hash_del_nodo]/[canal]/[sub-canal]` o `swarm://[hash_del_nodo]#[canal_id]` para entrar directamente a un sub-canal específico. El formato exacto se decidirá en la especificación de implementación.

### 3.3 Transporte

La base del transporte es **QUIC sobre UDP**, ejecutándose en espacio de usuario. QUIC fue elegido por tres razones técnicas importantes.

Primero, ofrece **multiplexación sin head-of-line blocking**: voz, video, archivos y metadatos viajan en flujos independientes dentro de la misma conexión, de modo que la pérdida de un paquete de un flujo no retrasa los demás. Esto es crítico para tiempo real.

Segundo, integra **TLS 1.3 nativo**. El cifrado no es una capa adicional opcional; está construido en el protocolo de transporte mismo, lo que reduce overhead y previene errores de configuración.

Tercero, **se ejecuta enteramente en espacio de usuario**, sin requerir privilegios elevados, interfaces de red virtuales, o módulos de kernel. Esto es esencial para que el daemon pueda instalarse y ejecutarse en cualquier dispositivo sin permisos especiales.

Para atravesar firewalls restrictivos, el puerto preferido es **UDP/443** con encapsulado tipo MASQUE (RFC 9298), lo que hace que el tráfico sea indistinguible de HTTPS normal a observadores casuales. Para redes que bloquean UDP arbitrario (algunos firewalls corporativos agresivos), hay fallback a WebSocket sobre TLS/443. Esta cascada — UDP nativo, MASQUE/443, WebSocket/443 — cubre prácticamente cualquier entorno donde la web normal funcione.

### 3.4 Códec de audio

El códec elegido para audio en tiempo real es **Opus**. Es el estándar de facto en la industria (WebRTC lo usa, las plataformas comerciales lo usan), soporta tasas de bits desde 6 hasta 510 kbps, tiene latencia mínima de aproximadamente 5 ms, e incluye Forward Error Correction integrada al nivel del códec. Se descartó la compresión basada en redes neuronales por su costo de CPU y batería en dispositivos móviles, que es incompatible con la simbiosis general del protocolo.

Para video, la decisión está deferida hasta que el sistema de audio sea funcional y haya datos reales sobre carga y rendimiento. Los candidatos principales son AV1 (calidad y eficiencia superiores) y VP9 (más maduro, menor costo computacional).

### 3.5 Forward Error Correction adaptativo

Cada paquete cifrado, antes de transmitirse, se divide en `N` fragmentos usando un esquema de Forward Error Correction donde solo `K` fragmentos son necesarios para reconstruir el original (con `K < N`). La razón `K/N` se ajusta dinámicamente según las condiciones del enjambre observadas mediante telemetría:

- En redes estables con pocos saltos: `N=4, K=3` (33% de overhead, tolera la pérdida de 1 fragmento).
- En redes volátiles con muchos saltos: `N=8, K=4` (100% de overhead, tolera la pérdida de hasta 4 fragmentos).
- En condiciones intermedias: razones intermedias.

Dos esquemas matemáticos están bajo evaluación: **Reed-Solomon clásico**, eficiente para `N` pequeño y bien entendido criptográficamente; y **fountain codes** tipo RaptorQ, más eficientes para `N` grande y para grupos heterogéneos donde los receptores tienen capacidades distintas.

El FEC adaptativo es lo que permite al protocolo tolerar la pérdida natural de paquetes en internet sin retransmisión, lo cual sería catastrófico para latencia de voz.

### 3.6 Multipath asimétrico

Los `N` fragmentos de un paquete no viajan por la misma ruta. El nodo emisor selecciona `N` rutas distintas hacia el receptor, basándose en la información de telemetría disponible (sección 3.10). El receptor reconstruye el paquete original tan pronto como recibe cualquier `K` de los `N` fragmentos; los que llegan tarde se descartan.

Este diseño aporta tres beneficios simultáneos:

**Resiliencia ante fallos**: la caída de un relay individual no corta la conversación.

**Distribución de carga**: ningún relay individual carga la totalidad del flujo. La carga se reparte entre los nodos disponibles según su capacidad declarada.

**Privacidad parcial estructural**: un relay que solo observa uno de los cuatro fragmentos no puede reconstruir el contenido aunque tuviera la llave. Esta protección no es absoluta — un atacante con muchos relays puede acumular la mayoría de fragmentos por volumen estadístico — pero eleva el costo del análisis de tráfico oportunista.

### 3.7 DAG amnésico y CRDTs efímeros

Para datos en tiempo real (voz, video, mensajes de chat instantáneos), los paquetes fluyen como un río validado temporalmente. Si llegan a tiempo, se procesan; si llegan tarde, se descartan. No hay almacenamiento persistente del flujo; no hay historial. Esto es un **DAG amnésico**: un grafo acíclico dirigido de paquetes que existe solo mientras la conversación dura.

Para el estado compartido del sub-canal — quién está conectado, quién tiene el micrófono, mensajes recientes en el chat scrollback — se usan **CRDTs** (Conflict-free Replicated Data Types). Los CRDTs son estructuras de datos que convergen automáticamente entre múltiples réplicas sin necesidad de un coordinador central. Cada participante mantiene su propia copia del estado en RAM, y las copias se sincronizan mediante actualizaciones diferenciales propagadas por el mismo transporte.

Cuando el último participante se desconecta del sub-canal, el estado se evapora. No queda en disco, no queda en un servidor, no queda en ningún lugar. Si más tarde alguien vuelve a entrar al hash del nodo, el sub-canal puede recrearse — pero sin memoria del anterior.

Esta amnesia es deliberada. Es lo que permite a la red operar sin almacenamiento centralizado y sin que ningún nodo acumule responsabilidad por el contenido histórico de otros.

### 3.8 Pub/Sub con hash de tópico

Cada sub-canal dentro de un nodo tiene un **hash de tópico** asociado, derivado de los identificadores del nodo y del sub-canal. Los nodos suscritos a ese hash retransmiten los paquetes etiquetados con él; los demás los ignoran. El mecanismo es similar en espíritu a sistemas de Pub/Sub conocidos como GossipSub, adaptado para aceptar fragmentos FEC y enrutamiento multipath.

La privacidad del contenido viene del **cifrado con la llave de sesión** del sub-canal, no del Pub/Sub. El hash de tópico es público por diseño — sin él, los relays no sabrían qué paquetes propagar. Este es un trade-off explícito: aceptamos que el grafo social (quién participa en qué sub-canal) sea parcialmente observable a un atacante con visibilidad amplia, a cambio de que el enrutamiento sea eficiente. La sección 8 (Modelo de amenaza) discute las implicaciones.

### 3.9 Transferencia de archivos efímera

Los archivos pesados se manejan con un mecanismo conceptualmente similar a IPFS pero con persistencia opt-in y por defecto efímera. El emisor divide el archivo en cientos de fragmentos pequeños, los esparce por la RAM volátil de los nodos del sub-canal, y publica el manifiesto criptográfico al receptor. El receptor descarga los fragmentos en paralelo desde múltiples fuentes, aprovechando la suma de anchos de banda de subida disponibles, y reconstruye el archivo localmente.

Cuando el sub-canal se cierra, los fragmentos en caché desaparecen sin dejar rastro en ningún disco. Si el archivo se quiere persistir, el receptor lo guarda explícitamente en su propio disco después de reconstruirlo; pero esa decisión es del receptor, no del protocolo, y no se replica automáticamente al resto de la red.

### 3.10 Telemetría Gossip

Cada nodo inyecta unos pocos bytes de metadatos en sus paquetes regulares anunciando su estado en tiempo real. Estos metadatos incluyen:

- Latencia promedio observada recientemente
- Jitter (variación de latencia)
- Pérdida de paquetes observada hacia los relays inmediatos
- Carga de CPU
- Profundidad de la cola de red
- Tipo de conexión declarado (wifi, 4G, 5G, fibra, VPS)
- Estado de batería en dispositivos móviles
- Disponibilidad declarada (modo activo, en background, batería crítica)

Los nodos vecinos agregan esta información para construir un mapa local del enjambre. Este mapa es lo que permite al algoritmo de selección de relays evitar saturar a nadie: no busca "el mejor nodo" (que se saturaría inmediatamente), sino los nodos que están **disponibles en este milisegundo exacto** y que cumplen los criterios mínimos. La carga se reparte como un fluido dinámico que esquiva los cuellos de botella en lugar de concentrarse en ellos.

La telemetría es **pasiva**: viaja embebida en paquetes que de todas formas se transmiten, sin tráfico adicional dedicado. Y es **local**: cada nodo solo tiene visibilidad de sus vecinos inmediatos, no de la red global. No hay un mapa centralizado de la red ni un servicio de monitoreo.

### 3.11 DHT distribuida para descubrimiento de pares

Para encontrar nodos que participan en un hash dado y para distribuir información de reputación persistente, el protocolo usa una **tabla hash distribuida (DHT)** organizada por proximidad XOR, en el estilo del algoritmo Kademlia. Cada nodo guarda solo una pequeña porción del espacio de claves — típicamente unos cientos de entradas — distribuida según su proximidad XOR a las claves. La consulta promedio resuelve en `O(log N)` saltos a través de la red.

La DHT almacena tres tipos de información:

- **`PeerID → endpoints conocidos`**: cómo contactar a un nodo (sus IPs, puertos, métodos de NAT traversal disponibles).
- **`PeerID → score de Proof of Relay`**: la reputación verificable acumulada por el nodo (sección 3.13).
- **`hash_de_tópico → lista de suscriptores`**: para descubrir quiénes participan en un sub-canal dado.

La DHT es resistente a fallos individuales por diseño: si un nodo desaparece, la información que guardaba se redistribuye a sus vecinos. No hay un coordinador.

### 3.12 NAT traversal en cascada

Más del ochenta por ciento de los usuarios residenciales están detrás de NAT, y muchos de ellos detrás de configuraciones agresivas (CGNAT en redes de operadores móviles, NATs simétricos en algunos hogares). Para que el protocolo sea usable en condiciones reales, implementa una cascada de estrategias de traversal, intentadas en paralelo:

| Nivel | Estrategia | Cobertura aproximada |
|-------|-----------|----------------------|
| 1 | Conexión directa (IP pública, IPv6) | Servidores, VPS, conexiones IPv6 con dual-stack |
| 2 | UPnP / NAT-PMP / PCP (mapeo automático del router) | ~60% de routers domésticos |
| 3 | STUN + hole punching | ~80% de NATs ("cone NATs") |
| 4 | Encapsulado MASQUE sobre UDP/443 | Firewalls corporativos restrictivos que permiten HTTPS |
| 5 | WebSocket sobre TLS/443 | Firewalls que bloquean UDP arbitrario |
| 6 | Relay ciego a través de un nodo público | CGNAT y NATs simétricos (último recurso) |

El daemon prueba estas estrategias en paralelo, no estrictamente secuencialmente. Si el Nivel 3 funciona en doscientos milisegundos, no espera a que el Nivel 4 termine. La selección final se basa en la latencia y estabilidad observadas.

### 3.13 Proof of Relay

La reputación de un nodo se basa estrictamente en su **comportamiento físico verificable**, no en una identidad declarada o en una reputación atribuida. Si un nodo retransmite paquetes ajenos rápidamente y sin perderlos, su Proof of Relay sube; si los descarta o los retiene, baja.

El esquema preliminar funciona así:

1. Cada paquete que un nodo retransmite lleva una firma del nodo receptor original certificando "recibí este paquete del nodo A vía el nodo B en el tiempo T". Esta firma es un commitment criptográfico simple, no un proof completo.
2. Periódicamente, las firmas acumuladas se agregan y se publican en la DHT como evidencia matemática del comportamiento de relay del nodo.
3. El score acumulado se pondera por la **diversidad de los nodos firmantes** (resistencia a colusión Sybil — si todos los firmantes son del mismo atacante, el score no sube de verdad) y por la **antigüedad** (un score alto requiere tiempo, no solo volumen instantáneo).

La fórmula exacta y las técnicas de prevención de fraude (firmas de relays falsos, double-counting, eclipse del verificador) son trabajo abierto. Hay precedentes en literatura académica relacionada con redes mixnet y en sistemas de almacenamiento distribuido como Filecoin (Proof of Spacetime), pero adaptarlos a un contexto de tiempo real con costos computacionales mínimos no es trivial. La sección 8 discute las amenazas que esto debe defender.

---

## 4. La capa de Nodo

### 4.1 El nodo como punto de encuentro efímero

Un nodo en RSRC **no es un servidor**. No es un lugar físico, no es una sala con paredes, no es propiedad de nadie. Es una abstracción: un punto de encuentro identificado por un hash criptográfico. Cuando alguien crea un nodo, lo único que hace es generar un hash y compartirlo. La IP del creador es relevante solo durante el primer encuentro inicial — funciona como mapa para que otros lleguen — pero en cuanto un segundo participante se conecta, ambos son entradas equivalentes al nodo. Cuando hay diez participantes, hay diez entradas. Cuando el creador se desconecta, el nodo sigue existiendo mientras quede al menos un participante.

Esta es una distinción importante: **el creador del nodo no es su dueño**. La llave que generó el hash no le otorga autoridad permanente. Al momento de la creación, el creador puede sugerir una libreta inicial (sección 5.4), pero después de eso no tiene poder estructural sobre el nodo. Es como un padre fundador: define las reglas iniciales y luego se va. Si quiere imponer cambios después, tiene que publicar nuevas versiones de su libreta y los participantes decidirán si las adoptan.

El nodo persiste mientras al menos una entidad — humano, donante, adoptante institucional — esté conectada al hash. Si todos se van, el hash queda válido pero **dormido**. Si más tarde alguien intenta conectarse al mismo hash y nadie responde, su cliente sabrá que el nodo está vacío y puede ofrecer al usuario crear una nueva sesión bajo el mismo hash, sin estado heredado.

### 4.2 Jerarquía interna: nodo, canales, sub-canales

Dentro de un nodo, la organización es jerárquica pero flexible. Un nodo contiene **canales** — divisiones funcionales lógicas — y los canales pueden contener **sub-canales** — agrupaciones más finas, generalmente efímeras.

Para una comunidad pequeña (cinco amigos jugando), el nodo tiene un solo canal y un solo sub-canal, los tres se confunden y nadie nota la jerarquía. Para una comunidad grande (un estudio de videojuegos al que se conectan millones de jugadores), el nodo tiene canales para distintas regiones, modos de juego, foros, y dentro de cada canal se forman sub-canales efímeros para grupos específicos (una squad de cuatro jugando una partida).

Los canales de nivel medio típicamente son **estructurados** por la GUI principal del nodo: el creador define qué canales existen y para qué sirven. Los sub-canales en cambio son típicamente **emergentes**: los crean los usuarios cuando se juntan, viven mientras dura la junta, y desaparecen cuando se disuelven. Esta distinción no la impone el protocolo — el protocolo solo conoce hashes de tópico — sino las convenciones de cada GUI.

### 4.3 Estados de un nodo: efímero, donante, institucional

No hay categorías rígidas de nodos en RSRC. Hay un solo tipo de nodo, que puede estar en distintos estados según cómo se opere:

**Estado efímero**: el nodo nace cuando un humano lo enciende y muere cuando lo apaga. Los amigos jugando, el usuario casual conversando con su grupo, el participante de una reunión puntual — todos son nodos efímeros. Su contribución a la red es proporcional al tiempo que están conectados, su reputación crece despacio, y el costo de operarlos es cero (es solo el daemon corriendo en su PC o teléfono).

**Estado donante**: el nodo está deliberadamente configurado para vivir más allá de la presencia humana inmediata. Un usuario o comunidad levanta un VPS de cinco dólares al mes corriendo el daemon en modo de relay puro: sin captura de micrófono, sin descompresión de medios, sin API de UI activa. Su único propósito es estar siempre presente, retransmitir paquetes opacos, y mantener el nodo del que forma parte vivo cuando los participantes humanos están ausentes.

**Estado adoptante institucional**: una empresa o comunidad grande integra RSRC en su producto. Cada usuario de su producto, al usarlo, automáticamente aporta a la red — pero también consume de ella. Un estudio de videojuegos integra el cliente RSRC en su juego; cuando seis millones de jugadores están conectados, hay seis millones de relays potenciales, y el estudio tiene infraestructura de comunicación masiva sin pagar por servidores adicionales. Los usuarios casuales se benefician sin saber que están contribuyendo; los usuarios institucionales se benefician porque obtienen escala gratis.

**Lo crítico es que los tres estados hablan el mismo protocolo**. No hay privilegios estructurales asignados a los donantes ni a los institucionales. Su mayor influencia en la red proviene de su uptime y su comportamiento honesto sostenido a lo largo del tiempo, no de una categoría especial. Un nodo donante de un año tiene más reputación que uno efímero de cinco minutos, simplemente porque ha demostrado más comportamiento verificable. Pero no porque sea de una "categoría superior".

### 4.4 Persistencia y continuidad

Un nodo en RSRC es persistente solo en la medida en que alguien quiera mantenerlo persistente. Esto es una elección de diseño deliberada: el protocolo no provee garantías de persistencia automáticas porque hacerlo requeriría infraestructura central, lo cual contradice la filosofía del proyecto.

Para grupos pequeños y casuales, la falta de persistencia automática no es un problema: si los cinco amigos se van, el nodo desaparece, y mañana crean otro. Es exactamente lo que pasa con una conversación de café — termina cuando termina.

Para comunidades, devs construyendo aplicaciones, o adoptantes institucionales que requieren continuidad, la solución es levantar un nodo donante. El costo es bajísimo (cinco dólares al mes por un VPS con RAM mínima, capaz de retransmitir varios mil paquetes por segundo) y accesible para casi cualquier hobbyista con un proyecto serio. Una comunidad activa no necesita mucho más; un estudio grande puede levantar nodos donantes en cada región del mundo.

Esto cambia la economía de mantener una comunidad online. Hoy, mantener un servidor de Discord para una comunidad pequeña es gratis pero implica dependencia total de Discord, y mantener algo más grande (un Mumble propio, un Matrix self-hosted) implica costos de varios cientos de dólares al mes en servidores, configuración constante, y exposición a abuso. En RSRC, la continuidad de cualquier comunidad cuesta lo mismo que un VPS mínimo, y la responsabilidad operativa es trivial: el daemon en modo donante no requiere mantenimiento activo.

### 4.5 Bootstrap y descubrimiento inicial

¿Cómo encuentra un nodo recién instalado a sus primeros pares? Esta pregunta — el problema de bootstrap — es uno de los problemas duros de cualquier red descentralizada.

Las opciones realistas son varias y se combinan:

**Nodos semilla bien conocidos**: una pequeña lista de nodos persistentes, mantenidos por voluntarios o por adoptantes institucionales, cuyas direcciones están embebidas en las GUIs como puntos de bootstrap. Esto es una forma de centralización suave — los nodos semilla son un punto de presión potencial — pero su impacto se limita al primer encuentro: una vez el nuevo cliente está conectado a la red, no necesita los semillas para seguir operando.

**mDNS local**: en redes locales (oficinas, hogares, eventos), el daemon puede usar multicast DNS para descubrir otros daemons en la misma red sin coordinación externa. Esto es ideal para casos de uso peer-to-peer hiper-locales y para arrancar grupos pequeños sin internet.

**Peer exchange con instancias previas**: si el daemon ya estuvo conectado antes, recuerda los pares con los que se comunicó y los usa como bootstrap en sesiones futuras.

**Hashes compartidos fuera de banda**: cuando alguien quiere unirse a un nodo específico, recibe el hash por canales externos al protocolo (un mensaje, un QR, un enlace en una página web). El daemon usa el hash para entrar directamente.

Ninguna de estas opciones es perfecta y todas tienen trade-offs documentados en la sección 11 (Problemas abiertos). Pero la combinación cubre la mayoría de los casos de uso reales sin introducir un punto único de falla.

---

## 5. La capa de Libretas

### 5.1 Filosofía: la moderación como composición

RSRC rechaza explícitamente la moderación centralizada. Pero también rechaza la fantasía de que "no hace falta moderar": cualquier red abierta de millones de personas tendrá spam, acoso, contenido ilegal, comportamiento abusivo. La pregunta correcta no es *si* moderar, sino *quién modera y bajo qué reglas*.

La respuesta de RSRC es **moderación composable**: las reglas viven en archivos firmados (libretas) que cualquiera puede publicar, suscribir o abandonar. No hay autoridad global; hay autoridades elegibles. Si yo confío en un moderador o en una comunidad mantenedora, me suscribo a su libreta y mi cliente aplica las reglas de esa libreta a mi experiencia. Si dejo de confiar, me desuscribo. Si ninguna libreta existente me convence, publico la mía y otros decidirán si suscribirse.

Esto es similar en espíritu a lo que están haciendo los protocolos AT (de Bluesky) y Nostr. La diferencia con RSRC es que las libretas no son solo listas de bloqueo — son la pieza central donde vive cualquier regla, política, reputación o curaduría que el sistema necesite. Y son objetos completamente externos al nodo: no son propiedad de nadie estructuralmente.

### 5.2 Anatomía de una libreta

Una libreta es un archivo firmado criptográficamente por su mantenedor (el dueño de la llave privada que la firmó). Contiene:

- Un **identificador** de la libreta y del mantenedor.
- Una **lista de entradas**, cada una con un PeerID afectado, una razón estructurada (spam, acoso, abuso, baja calidad técnica como relay, contenido ilegal de alguna categoría específica), un timestamp, y opcionalmente un hash de evidencia que vive en otro lugar.
- **Metadata** sobre la libreta misma: cuándo fue actualizada por última vez, qué alcance pretende cubrir, qué versión es.
- La **firma criptográfica** del mantenedor sobre todo el contenido.

```
{
  libreta_id: "...",
  mantenedor: "<PeerID_o_llave_pública>",
  alcance: "comunidad de habla hispana, foco en moderación de spam",
  version: 47,
  actualizada: "<timestamp>",
  entradas: [
    {
      peer_id: "...",
      razon: "spam",
      hash_evidencia: "...",
      timestamp: "..."
    },
    ...
  ],
  firma: "..."
}
```

Las libretas viven donde el mantenedor decida: un repositorio Git público, una URL en un servidor web, un sistema de archivos distribuido, un IPFS, incluso compartidas dentro del propio protocolo RSRC. La ubicación es transparente al mecanismo de suscripción — los clientes consumen la libreta desde donde sea, validan la firma, y aplican localmente.

### 5.3 Tipos de libreta

El protocolo soporta cuatro tipos principales, distinguidos por su alcance y por quién decide aplicarlos:

**Libretas de canal**: el creador del canal o sub-canal define una libreta específica para ese espacio. Si entras a ese sub-canal, aceptas la libreta — es condición de participación. Cuando el sub-canal desaparece, la libreta también, porque solo aplicaba ahí. Útil para grupos pequeños que quieren reglas claras: una squad jugando puede tener una mini-libreta que excluye a un usuario problemático del grupo, mientras dure la partida.

**Libretas personales**: cada usuario mantiene su propia lista de bloqueados, privada, que viaja con él entre canales y nodos. No es pública, no es compartible automáticamente, aplica solo a la experiencia de ese usuario. Si Alice tiene a Bob en su libreta personal, cuando Alice esté en cualquier sub-canal junto a Bob, su cliente filtrará lo que viene de Bob.

**Libretas públicas comunitarias**: mantenedores externos al nodo — voluntarios, organizaciones sin fines de lucro, comunidades especializadas — publican libretas que cualquiera puede suscribir. Son análogas a las listas de DNS bloqueadas tipo AdGuard, Pi-hole o NextDNS: alguien hace el trabajo curatorial, otros se benefician al suscribirse. La reputación del mantenedor emerge del número y calidad de sus suscriptores.

**Libretas institucionales**: cuando una GUI o un adoptante institucional define una experiencia curada, puede traer su propia libreta empaquetada. Quien usa esa GUI obtiene la libreta por defecto. Por ejemplo, un estudio de videojuegos integra RSRC en su juego y embarca con su libreta de jugadores baneados por toxicidad o trampas; sus jugadores, al usar el cliente oficial, aplican esa libreta automáticamente. Pero si un jugador entra al mismo nodo desde un cliente RSRC genérico de terceros, esa libreta no se aplica — el jugador puede contribuir bandwidth al nodo del estudio sin estar bajo sus reglas, aunque tampoco recibe los beneficios de la curación oficial.

### 5.4 Bloquear es ignorar, no expulsar

Un punto importante de la mecánica: cuando yo tengo a alguien en mi libreta (sea cual sea), mi cliente:

- **No le envía mis paquetes** (no participa en mis sub-canales activos).
- **No descifra los suyos** dirigidos a mí (no le doy llaves de sesión).
- **Pero sí puede seguir relayeando paquetes opacos** a través de mí, si la red lo enruta así.

El bloqueo no es expulsión de la red. El bloqueado **sigue contribuyendo** al transporte general — sigue siendo un participante útil estructuralmente — solo no participa de las conversaciones de quienes lo bloquearon. Esto es importante por dos razones.

Primero, evita que el bloqueo sea un arma de censura estructural. Si bloquear significara expulsar de la red, bastaría con que un actor poderoso publicara una libreta agresiva para excluir nodos de toda la infraestructura. Como bloquear solo significa ignorar, el bloqueo es una decisión local de cada suscriptor, no un acto de exclusión global.

Segundo, mantiene la simbiosis: incluso un nodo bloqueado por muchos sigue aportando a la red. La capacidad colectiva no se reduce por la moderación.

### 5.5 Reputación como suma de suscripciones

No hay un score numérico global de reputación en RSRC. La reputación de una libreta — y por extensión, la influencia indirecta de su mantenedor — emerge naturalmente del **número y la calidad de sus suscriptores**. Si miles de canales y millones de usuarios se suscriben a la libreta de un mantenedor, ese mantenedor tiene peso real en la red. Pero solo entre quienes lo eligieron. Quien no se suscribe, no se ve afectado por sus decisiones.

Esto crea un mercado abierto de criterios de moderación. Las libretas compiten por suscriptores demostrando consistencia, transparencia, justicia. Las libretas que abusan, que añaden bloqueos arbitrarios, que mantienen políticas opacas, pierden suscriptores. Es exactamente el modelo que sostiene ecosistemas como las listas de AdGuard, los filtros de uBlock Origin, las listas de bloqueo en Twitter y Bluesky, o las páginas amarillas de la era pre-Google: alguien curados, otros eligen confiar.

La reputación de un PeerID individual (no de una libreta) es entonces emergente: si muchas libretas ampliamente suscritas lo marcan, su acceso efectivo a la red está limitado en muchos contextos; si ninguna libreta lo marca, está libre. Esta reputación no es global ni autoritativa — es una propiedad estadística que depende de a qué libretas mira el observador.

### 5.6 Sucesión y abandono de libretas

¿Qué pasa cuando el mantenedor de una libreta importante desaparece? Tres escenarios realistas:

**Congelación natural**: la libreta deja de actualizarse. Sus suscriptores siguen teniendo la última versión, válida pero estática. Para muchos casos esto es aceptable — la mayoría de las entradas en una libreta de bloqueo siguen siendo relevantes mucho después de su última actualización.

**Fork comunitario**: alguien toma la última versión publicada y empieza a mantenerla bajo su propia llave. Los suscriptores antiguos pueden migrar al fork si confían en el nuevo mantenedor, o seguir con la versión congelada, o migrar a una libreta completamente distinta. Esto es exactamente cómo funcionan los repositorios de código abandonados en open source: si el proyecto importa, alguien lo continúa.

**Multi-firma desde el inicio**: para libretas críticas que su mantenedor quiere que sobrevivan a su propia desaparición, el mantenedor puede configurar la libreta como multi-firma desde el inicio, designando N firmantes y requiriendo que M de ellos firmen cualquier cambio. Si el mantenedor original desaparece pero los demás firmantes siguen, la libreta sigue evolucionando.

Esto se aplica también al caso del **adoptante institucional que quiebra**. Si un estudio de videojuegos cae, su libreta se congela. Sus usuarios que la tenían suscrita pueden mantener la versión congelada, forkearla, o migrar. El nodo del estudio sigue existiendo (porque el nodo nunca dependió de la libreta), y los usuarios siguen comunicándose. La continuidad del nodo y la continuidad de la libreta son independientes.

---

## 6. La capa de GUIs

### 6.1 La GUI como capa de política suave

Una GUI en RSRC es cualquier aplicación que consume el protocolo y lo presenta a un humano. Puede ser una app de escritorio, una app móvil, una integración en un videojuego, una página web, un plugin de un IDE, lo que sea. Las GUIs son donde la diversidad de expresión del proyecto vive: cada una decide para quién está hecha, qué hashes promueve, qué libretas trae predefinidas, qué políticas exige a sus usuarios.

Esta es la capa donde la **política suave** se ejerce. La política suave es:

- **Sugerir** ciertas libretas como predeterminadas a los usuarios.
- **Exigir** ciertas libretas como condición de uso de la GUI específicamente (no del nodo).
- **Curar** la lista de hashes promovidos en la interfaz (no impide visitar otros).
- **Definir** mecanismos de recuperación de identidad apropiados al tipo de usuario.
- **Filtrar** o presentar la información de manera específica al contexto de uso.

Lo crítico es la palabra "suave": las decisiones de la GUI **vinculan solo a sus propios usuarios voluntarios**. Si un usuario no acepta las políticas de una GUI, simplemente usa otra GUI. La GUI no puede impedir que el mismo usuario, en otra aplicación, visite el mismo nodo, hable con la misma gente, suscriba diferentes libretas.

### 6.2 Sugerir versus exigir

Las GUIs se distinguen por dónde están en el espectro entre **sugerir** y **exigir**:

Una GUI minimalista, agnóstica, orientada a usuarios técnicos podría no traer ninguna libreta predefinida y pedir al usuario que configure todo manualmente. Funciona como un cliente IRC clásico: te da las herramientas y te quitas.

Una GUI orientada a usuarios casuales podría traer libretas predefinidas razonables y curar una lista de hashes recomendados, pero permitir al usuario cambiarlos en cualquier momento. Es similar a cómo un navegador moderno trae motor de búsqueda predeterminado pero deja cambiarlo.

Una GUI corporativa o institucional puede exigir libretas específicas para usar la GUI: "si quieres usar nuestro cliente, tienes que aceptar nuestra libreta de moderación". El usuario que no acepta no puede usar esa GUI — pero puede usar cualquier otra GUI sobre el mismo nodo, sin esas libretas. La GUI tiene poder sobre su propia experiencia, no sobre el usuario en abstracto.

Esta diversidad de aproximaciones es deseable. RSRC no privilegia a ninguna; las cuatro coexisten, y los usuarios eligen según sus necesidades.

### 6.3 Coexistencia: el mismo nodo desde múltiples GUIs

Una propiedad importante del modelo es que **diferentes GUIs pueden conectarse al mismo nodo simultáneamente con políticas distintas**. El nodo no impone reglas; cada GUI las trae para sus propios usuarios.

Considera un nodo grande de un estudio de videojuegos. Sus jugadores oficiales usan el cliente del estudio, suscritos por defecto a la libreta del estudio (que excluye tramposos y abusadores conocidos). Un usuario técnico, curioso o crítico puede entrar al mismo nodo desde un cliente RSRC genérico, sin la libreta del estudio. Ese usuario verá lo mismo que los demás participantes salvo que no estará protegido (ni restringido) por las reglas del estudio. Si el estudio tiene a un PeerID en su libreta y ese usuario no, el usuario verá los mensajes de ese PeerID; los jugadores oficiales no.

Esto resuelve algo importante: **las GUIs institucionales no monopolizan el acceso al nodo**. Cualquier desarrollador externo puede construir una GUI alternativa que se conecte al nodo de un estudio grande, ofrecer una experiencia distinta, atraer un subconjunto de usuarios. La red sigue siendo la misma, los participantes siguen siendo los mismos, solo la curaduría cambia.

Esta es la diferencia fundamental con un sistema centralizado tipo Discord: en Discord, el "servidor" lo controla quien lo crea, y la única manera de acceder es a través del cliente oficial. En RSRC, el nodo es un punto de encuentro abierto, y las GUIs son lentes a través de las cuales se ve.

### 6.4 Identidad y recuperación a nivel de GUI

La gestión de la identidad criptográfica del usuario — generación de la llave, almacenamiento, backup, recuperación — vive en la capa de GUI, no en el protocolo. El protocolo solo sabe de llaves: si tienes la llave correcta, eres tú; si la perdiste, eres alguien nuevo.

Esto da espacio para que cada GUI ofrezca el mecanismo apropiado a su tipo de usuario:

**GUIs básicas** generan la llave automáticamente y le piden al usuario una passphrase. Si pierde la llave, pierde su PeerID y empieza de cero. Es lo equivalente a perder la sesión de Discord — molesto pero no catastrófico para un usuario casual cuya reputación era baja igualmente.

**GUIs avanzadas** ofrecen mecanismos opcionales: backup cifrado de la llave en la nube del propio usuario, derivación tipo BIP39 desde una passphrase recordada, integración con hardware wallets, recuperación social donde N de M amigos firman criptográficamente que una nueva llave es la misma persona. El usuario que valora su reputación puede elegir una GUI que ofrezca estos mecanismos.

**GUIs institucionales** pueden atar la identidad RSRC a sistemas internos del proveedor: "si pierdes tu llave de Fortnite, te damos una nueva y la firmamos como tuya en nuestra libreta". Esa recuperación solo aplica dentro del ámbito de esa institución (la libreta del estudio te reconoce como continuidad), pero para el resto de la red eres un usuario nuevo.

La diversidad de enfoques no es accidental. La identidad personal en internet es un problema mal resuelto en general, y RSRC reconoce que distintos usuarios tienen distintas necesidades. El protocolo no impone una solución; deja que las GUIs experimenten y converjan donde haga sentido.

### 6.5 Resistencia legal del modelo

Una propiedad lateral, no menor, del modelo de cinco capas es que **distribuye la responsabilidad legal** de manera que ningún punto del sistema concentra todo el riesgo.

El protocolo es un estándar abierto, análogo a SMTP, BitTorrent o HTTP. No tiene operador. Las jurisdicciones que regulan operadores no tienen un blanco directo aquí.

Las GUIs sí tienen operadores: la empresa o individuo que publica una GUI es identificable y responsable de las decisiones de su software. Si una jurisdicción exige cumplimiento (por ejemplo, requiere que se filtre cierto contenido ilegal), esa exigencia se dirige a las GUIs operando en esa jurisdicción, no al protocolo en abstracto. Las GUIs cumplen incorporando libretas específicas a sus distribuciones, modificando su UI, o limitando su funcionalidad — exactamente como un navegador web cumple con leyes locales sin que eso le quite responsabilidad al protocolo HTTP.

Las libretas tienen mantenedores identificables (la llave que las firma). Pero no tienen autoridad estructural — solo la influencia que sus suscriptores les dan. Una libreta que abusa pierde suscriptores; una libreta que cumple con regulaciones específicas las cumple para sus suscriptores voluntarios.

Los usuarios tienen identidades criptográficas, pero esas identidades no están atadas a identidades civiles a menos que el usuario voluntariamente lo haga. Las jurisdicciones que persiguen comportamiento individual lo hacen como siempre — investigación, evidencia, debido proceso — sin contar con metadatos servidos por una empresa central.

Esta distribución no es una promesa de impunidad ni un escudo absoluto. Es un reconocimiento de que la responsabilidad debe vivir donde se ejerce el poder. Si las GUIs pueden imponer políticas a sus usuarios, las GUIs son responsables de esas políticas. Si los usuarios pueden actuar sobre la red, los usuarios son responsables de sus actos. Si el protocolo no impone nada, el protocolo no carga con la responsabilidad de imponer nada.

---

## 7. La capa del Usuario

### 7.1 Autoridad final

Por encima de todas las demás capas está el usuario. El usuario:

- Elige qué GUI instalar.
- Elige a qué libretas suscribirse.
- Elige qué hashes visitar.
- Elige qué identidad usar (efímera o persistente, una identidad o múltiples).
- Elige cómo gestionar sus llaves criptográficas.
- Elige cuándo y cómo participar en la red.

Esta libertad es **estructural**: está garantizada por el diseño del protocolo, no concedida por una capa superior. Ninguna GUI, ninguna libreta, ningún nodo, puede sobrescribir las decisiones del usuario. Una GUI puede decir "no me uses si no aceptas estas reglas", y el usuario es libre de buscar otra GUI. Una libreta puede tener al usuario en su lista de bloqueo, y el usuario puede ignorar esa libreta o cambiar de identidad. Un nodo puede tener una libreta exigida y el usuario puede no entrar a ese nodo.

La autoridad del usuario no se negocia ni se compra; se ejerce.

### 7.2 Identidad criptográfica como propiedad personal

La identidad de un usuario en RSRC es exactamente una llave privada. Quien tiene la llave es el usuario; quien no la tiene, no lo es. No hay una autoridad que pueda decir lo contrario, no hay un proceso de recuperación de cuentas vía email, no hay un departamento de soporte al cual pedir restitución.

Esto es duro pero es coherente con el modelo descentralizado. La centralización tradicional ofrece "recuperación de cuenta" porque la empresa tiene el poder de decidir quién es quién — pero ese mismo poder es lo que la convierte en un punto de control. RSRC trade esa comodidad por libertad: el usuario es responsable de sus llaves de la misma manera que es responsable de sus propias llaves físicas.

Las GUIs, como se discutió en 6.4, pueden ofrecer mecanismos para hacer esta responsabilidad más manejable: backups cifrados, frases mnemónicas, recuperación social. Pero el protocolo en sí no provee garantías de recuperación. Si pierdes tu llave y no tenías backup, pierdes tu identidad y empiezas de cero. Tu reputación acumulada se queda en la llave perdida, intransferible.

### 7.3 Recuperación en niveles

La recuperación de identidad funciona en niveles, según las decisiones del usuario y las capacidades de la GUI que use.

**Nivel cero — sin recuperación**: el usuario nunca configuró backup. Si pierde el dispositivo o la passphrase, su identidad muere. Empieza de cero. Para usuarios casuales sin reputación importante, este nivel es perfectamente aceptable y de hecho preserva el anonimato máximo.

**Nivel uno — backup auto-gestionado**: el usuario exporta una versión cifrada de su llave y la guarda en algún lugar (un USB, otro dispositivo, un servicio de almacenamiento). Si pierde el primario, restaura del backup. La GUI puede facilitar este proceso pero la responsabilidad operativa es del usuario.

**Nivel dos — recuperación derivada**: el usuario deriva su llave de una passphrase suficientemente fuerte usando esquemas tipo BIP39 (las "seed phrases" de las wallets de criptomonedas). Si recuerda la passphrase, puede regenerar la llave en cualquier dispositivo. Pone la responsabilidad en recordar (o guardar en un lugar seguro) doce o veinticuatro palabras.

**Nivel tres — recuperación social**: el usuario designa N personas de confianza (amigos, familia, contadores). Si pierde la llave, una mayoría M de ellos firma una atestación criptográfica de que una nueva llave es la misma persona. Las libretas a las que el usuario estaba suscrito (o, más precisamente, las libretas que lo conocían a él) pueden aceptar esta atestación y reconectar la nueva llave con la reputación pasada.

**Nivel cuatro — recuperación institucional**: el usuario está vinculado a una institución (una GUI corporativa, un proveedor) que mantiene un registro interno de su identidad. Si pierde la llave, la institución le emite una nueva y la firma. Esto recupera la reputación dentro del ámbito de esa institución, pero no fuera.

Cada nivel sucesivo ofrece más resilencia a costa de complejidad o de superficie de ataque adicional. El usuario elige el nivel según el valor que le da a su identidad y la complejidad que está dispuesto a aceptar.

### 7.4 Privacidad por composición

La privacidad de un usuario en RSRC no es un parámetro único — es el resultado de las decisiones que toma a lo largo de las capas:

- **A nivel de protocolo**: cifrado de extremo a extremo siempre, identidad como llave criptográfica sin vinculación a identidad civil, hashes de sub-canal públicos pero contenido opaco.
- **A nivel de nodo**: ninguna persistencia obligatoria, nada queda en disco después del cierre del sub-canal salvo lo que el usuario explícitamente guarde.
- **A nivel de libretas**: el usuario decide qué libretas seguir; libretas que requieren información personal son opcionales.
- **A nivel de GUI**: el usuario elige GUIs que respetan sus preferencias de privacidad (no telemetría, no integración con identidad civil, etc.).
- **A nivel de usuario**: el usuario puede mantener múltiples identidades (una efímera, una persistente para reputación, una privada para conversaciones íntimas) y rotar entre ellas según contexto.

Ninguna de estas decisiones individuales garantiza privacidad absoluta. Su composición sí ofrece un nivel de privacidad significativamente superior al de cualquier servicio centralizado. Y, crucialmente, **la privacidad por composición no requiere confianza en ningún operador**. El usuario no tiene que confiar en RSRC para que su privacidad funcione; tiene que entender el modelo y tomar decisiones consistentes con sus prioridades.

---

## 8. Modelo de amenaza

Esta sección es deliberadamente honesta sobre lo que RSRC protege y lo que no protege. La transparencia sobre los límites del diseño es una parte de la propuesta, no un anexo.

### 8.1 Lo que RSRC protege

**Confidencialidad del contenido**. Cifrado de extremo a extremo con llaves de sesión derivadas por participante. Solo los participantes legítimos de un sub-canal pueden descifrar la voz, video o mensajes que circulan ahí. Ni los relays intermedios ni los observadores externos tienen acceso al contenido.

**Integridad del contenido**. Cada paquete está firmado o autenticado criptográficamente. Modificación en tránsito es detectable.

**Disponibilidad bajo fallo natural**. La combinación de FEC redundante, multipath asimétrico y selección adaptativa de relays tolera la caída individual de nodos sin interrupción audible. Si un relay falla, los demás compensan.

**Resistencia a censura por bloqueo de servidor**. No hay servidor que bloquear. Una autoridad puede bloquear una GUI específica, pero los usuarios migran a otras GUIs sobre el mismo protocolo y la misma red.

**Resistencia a censura por bloqueo de IP o puerto**. El encapsulado MASQUE sobre UDP/443 hace que el tráfico sea indistinguible de HTTPS normal a observadores casuales. Bloquear RSRC requiere bloquear HTTPS, lo cual rompe internet para todos.

**Resistencia a manipulación de nombres**. No existen nombres legibles a nivel de protocolo, así que no hay sistema de nombres que comprometer.

### 8.2 Lo que RSRC no resuelve

**Anonimato fuerte tipo Tor**. RSRC no es un sistema de onion routing. Un adversario con visibilidad amplia de la red puede correlacionar tráfico por timing y volumen para inferir el grafo social — quién habla con quién, cuándo, con qué frecuencia. Los hashes de tópico públicos, necesarios para que el Pub/Sub funcione, son una fuente importante de información para análisis de tráfico. Quien necesite anonimato real debe usar Tor o sistemas equivalentes en paralelo, no asumir que RSRC sustituye a esos.

**Privacidad contra Sybils masivos en sub-canales pequeños**. Si un atacante despliega cien nodos en un sub-canal de diez personas, recibe la mayoría de los fragmentos por volumen estadístico. No descifra contenido (sin la llave de sesión), pero acumula material para criptoanálisis a largo plazo y para análisis de comportamiento. Sub-canales muy pequeños son vulnerables a saturación por atacantes determinados.

**Eclipse attacks**. Un atacante que controle suficientes nodos en la vecindad DHT de un objetivo puede aislarlo, filtrar lo que ve, y fabricar respuestas falsas. Las mitigaciones (diversidad forzada en selección de relays basada en geolocalización aproximada, sistema autónomo IP, antigüedad) reducen pero no eliminan el riesgo.

**Censura selectiva por relays maliciosos**. Un relay puede aceptar paquetes y silenciosamente descartarlos. La mitigación es FEC más multipath: si un relay descarta, los demás compensan. Pero un atacante que controla mayoría de los caminos disponibles entre dos puntos puede degradar selectivamente conversaciones específicas. La defensa real es la diversidad de caminos, no una garantía absoluta.

**Coerción del usuario individual**. Si alguien le quita el dispositivo o la llave a un usuario, ese usuario no tiene defensa criptográfica. Esta es una limitación de cualquier sistema basado en llaves, no de RSRC específicamente.

### 8.3 Sybil: el problema abierto que nadie resuelve

El ataque Sybil — un actor crea muchas identidades falsas para obtener influencia desproporcionada — es **el problema abierto principal de toda red descentralizada**. Es importante decirlo claramente: ningún sistema descentralizado lo ha resuelto sin imponer costos significativos. Tor tiene Sybils. Bitcoin tiene Sybils mitigados solo por el costo extremo de Proof of Work. Ethereum los mitiga con Proof of Stake, que requiere capital. Sistemas basados en identidad civil verificada (algunos proyectos de identidad descentralizada) los resuelven traicionando el anonimato.

RSRC no resuelve Sybil. Lo que hace es elevar el costo del ataque mediante una combinación de defensas que, en conjunto, filtran la mayoría de los atacantes oportunistas pero no resisten a actores con recursos sostenidos masivos.

**Defensa por tiempo**. La reputación basada en Proof of Relay verificable acumula con el tiempo. Levantar mil nodos cuesta una hora; hacer que esos mil nodos parezcan tener seis meses de comportamiento honesto cuesta seis meses de operación honesta efectiva. Para entonces, el atacante ya invirtió recursos significativos — y si su comportamiento es genuinamente honesto durante ese tiempo, en la práctica está aportando a la red.

**Defensa por diversidad estructural**. El algoritmo de selección de relays no concentra tráfico en una sola región geográfica, un solo sistema autónomo IP, o un solo rango de fechas de creación de identidad. Si un atacante tiene mil nodos pero todos en el mismo datacenter, la red prefiere distribuir entre nodos diversos. No detecta los Sybils individualmente, pero los diluye.

**Defensa por composición de libretas**. Si una comunidad reconoce un patrón de Sybils, las libretas comunitarias pueden marcar los PeerIDs implicados. Los suscriptores de esas libretas se protegen. La protección no es global, pero las comunidades coordinadas obtienen protección efectiva.

**Defensa por escala económica**. Para atacantes que apuntan a un sub-canal pequeño, el costo de Sybils es alto en proporción al valor del ataque. Para atacantes que apuntan a la red entera, el costo escala con la red — atacar a una red de millones requiere recursos masivos.

Lo que RSRC no defiende: actores con escala de estado-nación, atacantes corporativos con presupuestos masivos sostenidos, ataques de gran duración con paciencia. Para esos, el costo está dentro de su rango y las defensas son insuficientes. La estrategia honesta es admitirlo en la documentación, no fingir lo contrario.

### 8.4 Mitigaciones disponibles con costo

Para usuarios que requieran protección adicional contra análisis de tráfico, futuras versiones del protocolo contemplarán mitigaciones opcionales con costos explícitos:

**Padding de paquetes**: uniformizar tamaños de paquete para ocultar patrones de habla versus silencio, audio versus video, archivos versus voz. Costo aproximado: veinte por ciento más de ancho de banda.

**Cover traffic**: paquetes ruido cuando el usuario está callado, para hacer indistinguible el periodo de actividad del periodo de inactividad. Costo: ancho de banda constante incluso sin actividad real.

**Rotación de hashes de tópico**: los identificadores públicos de sub-canal cambian periódicamente para dificultar correlación a largo plazo. Costo: complejidad operativa de re-suscripción y posible interrupción de conexión.

**Modo onion opcional**: enrutamiento por múltiples saltos sin conocimiento intermedio del origen ni destino, al costo de latencia inaceptable para audio en vivo. Útil solo para chat de texto sensible o para envío diferido de archivos.

Estas mitigaciones son **opcionales y configurables por sub-canal**. RSRC nunca pretenderá ser Tor; quien necesite anonimato fuerte debe combinar RSRC con sistemas dedicados a anonimato.

### 8.5 Defensa por capas: el papel de cada capa

Una propiedad importante del modelo de cinco capas es que **cada amenaza se defiende en la capa apropiada**, no en una capa única que cargue toda la responsabilidad.

Las amenazas al **transporte** (interceptación, modificación, denegación) se defienden en la capa de Protocolo: cifrado, firmas, multipath, FEC.

Las amenazas a la **persistencia** (que un nodo desaparezca y se pierda continuidad) se defienden en la capa de Nodo: nodos donantes, hashes estables.

Las amenazas a la **convivencia** (spam, abuso, contenido tóxico) se defienden en la capa de Libretas: moderación composable, suscripción voluntaria.

Las amenazas a la **experiencia** (políticas inadecuadas, presión externa sobre operadores) se defienden en la capa de GUIs: diversidad de implementaciones, posibilidad de migrar.

Las amenazas a la **autonomía** (coerción, identidad comprometida) se defienden en la capa de Usuario: gestión de llaves, niveles de recuperación, identidades múltiples.

Ninguna capa intenta defender contra todas las amenazas. Cada una tiene su trabajo. La composición es lo que hace al sistema robusto.

---

## 9. Casos de uso

Estos casos ilustran cómo el protocolo opera en condiciones reales. Cada uno usa las cinco capas, aunque los participantes no necesitan saberlo.

### 9.1 Cinco amigos jugando online

Un grupo de cinco amigos quiere voz mientras juegan. Uno de ellos abre una GUI (cualquiera) y crea un nuevo nodo. La GUI genera un hash, le asigna un canal único y un sub-canal "voz", y le da al usuario un enlace compartible. El usuario manda el enlace a sus cuatro amigos por WhatsApp.

Cada amigo abre el enlace en su propia GUI (no necesariamente la misma). Los cinco daemons se descubren mutuamente vía la información embebida en el enlace y el bootstrap inicial. Empieza la conversación: cada paquete de voz se divide en cuatro fragmentos, cada uno enviado por una ruta distinta entre los participantes, reconstruido por los receptores. La selección de rutas se ajusta en tiempo real según latencia y batería.

Si uno de los amigos pierde conexión un momento, los otros cuatro siguen sin interrupción. Si vuelve, se reincorpora. Si todos cierran, el sub-canal desaparece. Mañana crean otro.

Ninguna empresa intermedia. Ningún costo. Ninguna identidad civil revelada. La GUI puede ser de cualquier desarrollador; el protocolo es el mismo.

### 9.2 Un estudio de videojuegos a escala

Un estudio operando algo a la escala de un juego multijugador masivo decide adoptar RSRC. Integra un cliente RSRC en su juego. El hash del nodo del estudio está predefinido en el cliente: cuando un jugador inicia el juego, automáticamente se conecta a ese nodo, transparente para el jugador.

El estudio publica su libreta — anti-trampa, anti-toxicidad, jugadores baneados por abuso — en su propia infraestructura. El cliente del estudio embarca esa libreta como predeterminada. Los seis millones de jugadores conectados constituyen la red: cada uno es relay potencial para los demás. Una squad de cuatro jugando una partida específica ocupa un sub-canal con su propia libreta temporal (los participantes de esa partida); su voz viaja entre ellos pero también ayuda a transportar los fragmentos opacos de otras squads que coincidentemente los necesiten como relays.

El estudio no paga servidores de comunicación. La capacidad colectiva escala con el número de jugadores: más usuarios, más capacidad. Si el estudio quiebra, su libreta se congela pero los jugadores que ya estaban conectados pueden seguir comunicándose entre sí, posiblemente migrando a una libreta comunitaria mantenida por la base de fanáticos. El nodo, mientras tenga participantes, sigue.

Un usuario crítico, técnico, puede entrar al mismo nodo desde un cliente RSRC genérico no afiliado al estudio. No tiene la libreta del estudio aplicada, así que ve los mensajes de gente que el estudio había marcado. Su contribución de bandwidth ayuda igual al resto de la red. El estudio no puede impedirle el acceso al nodo (no es dueño del nodo) — solo puede excluirlo de su libreta, lo cual significa que los jugadores que usan el cliente oficial no le ven, pero los que usan otras GUIs sí.

### 9.3 Una comunidad que quiere durar

Un colectivo regional, un club de lectura, una red de apoyo mutuo, un grupo de amigos que valora su comunidad — quieren un espacio que dure años, sin pagar a Discord, sin que dependa de una sola persona, sin que sea trivialmente censurable.

Crean un nodo. Uno de los miembros, o un voluntario rotativo, levanta un nodo donante en un VPS de cinco dólares al mes. Ese VPS corre el daemon en modo relay puro: sin micrófono, sin UI, sin nada salvo retransmisión. El nodo persiste mientras el VPS exista, lo cual cuesta sesenta dólares al año.

A medida que la comunidad crece, otros miembros levantan sus propios nodos donantes. Al año, hay cinco VPS distribuidos manteniendo el nodo. Si uno cae, los otros siguen. La comunidad ahora es resiliente: ningún miembro individual la sostiene, ninguna empresa la podría apagar.

Mantienen su propia libreta interna — quién tiene poder de moderación, qué reglas aplican — firmada por un comité de miembros de confianza con multi-firma. Pueden suscribirse adicionalmente a libretas públicas comunitarias para protección general (anti-spam, anti-abuso amplio). Si en cinco años el comité de moderación cambia, lo refleja en la libreta firmada, sin afectar el funcionamiento del nodo.

### 9.4 Un desarrollador construyendo una nueva aplicación

Una desarrolladora quiere construir algo nuevo — una red social orientada a poesía, una herramienta colaborativa para investigadores, un servicio de streaming de música indie. Tradicionalmente, esto implicaría servir infraestructura: AWS, autenticación, moderación, escalado, costos crecientes.

Construye su aplicación como una GUI sobre RSRC. Sus usuarios obtienen comunicación, presencia, transferencia de archivos, identidad criptográfica — todo del protocolo, sin ella tener que implementar nada de eso. Su trabajo se concentra en lo que hace única su aplicación: la interfaz, las características específicas, las libretas curadas para su audiencia.

Sus usuarios pueden migrar entre su GUI y otras sin perder acceso a la red — la red no es de ella, es del protocolo. Pero su GUI ofrece una experiencia distintiva: sus libretas, sus convenciones de UI, su comunidad de usuarios. Si la desarrolladora abandona el proyecto, la red sigue, y sus usuarios pueden moverse a otra GUI similar.

Esto cambia el cálculo económico de construir software de comunicación. El costo de entrada es despreciable comparado con construir infraestructura propia. La diferenciación se concentra en producto y comunidad, no en plomería.

### 9.5 Un usuario en un entorno restrictivo

Alguien en un país que filtra o bloquea servicios de comunicación corporativos. El tráfico RSRC se ve como HTTPS normal sobre UDP/443 — indistinguible del navegador web. La operadora telefónica o el firewall del estado no puede bloquearlo sin romper internet entera.

El usuario obtiene un hash de un canal de su confianza por canales fuera de banda — un papel pasado en persona, un mensaje en otra app, una mención en una conversación. Lo introduce en su cliente RSRC y se une. No necesita teléfono, email, ni identidad civil. Su PeerID es una llave criptográfica generada localmente.

Si la GUI específica que estaba usando es bloqueada por el estado, descarga otra GUI distinta que habla el mismo protocolo. Su identidad criptográfica viaja con él (si tomó precauciones de backup). Su acceso a la red sigue.

La protección no es absoluta — un análisis de tráfico sostenido por la operadora podría detectar patrones — pero el costo de hacerlo es mucho mayor que el costo de bloquear un servicio centralizado, y para un atacante con recursos limitados, el ataque deja de ser económico.

---

## 10. Trabajos relacionados

RSRC no inventa el campo. Aprende de y se construye sobre décadas de trabajo previo. Las comparaciones no son competitivas — son agradecimientos a los proyectos que demostraron qué funciona y qué no.

**Tor** demostró que onion routing es viable a escala y que un protocolo descentralizado puede sobrevivir presión sostenida de actores poderosos durante décadas. Su modelo de relays voluntarios es la inspiración directa para los nodos donantes de RSRC. Sin embargo, Tor está optimizado para anonimato, no para latencia baja, y por tanto no funciona para audio en vivo. RSRC trade anonimato fuerte por usabilidad en tiempo real.

**libp2p** y **IPFS** (de Protocol Labs) son las implementaciones modernas más maduras de descubrimiento de pares basado en DHT y de Pub/Sub distribuido. Sus algoritmos (Kademlia, GossipSub) son referencias directas para la capa de Protocolo de RSRC. Si en algún momento conviene reutilizar partes de su implementación en lugar de reescribir desde cero, esa es una decisión táctica que se tomará cuando llegue el momento de implementar; el diseño de RSRC no depende de ello.

**Veilid** (de Cult of the Dead Cow) es el proyecto contemporáneo más cercano a RSRC en filosofía: protocolo descentralizado, sin servidores, foco en privacidad, escrito en Rust. La diferencia principal es estructural: Veilid no separa explícitamente las cinco capas que RSRC propone, particularmente la capa de GUI como capa de política suave. Vale la pena estudiar Veilid como referencia y posiblemente colaborar con sus mantenedores en problemas comunes.

**Briar** demostró que la mensajería peer-to-peer sobre Tor funciona y que un modelo de amenaza fuerte puede coexistir con una experiencia de usuario aceptable. Su trabajo académico sobre privacidad en redes distribuidas es relevante directamente.

**Matrix** introdujo la federación moderna a la mensajería, pero sus servidores (homeservers) tienen poder real sobre los usuarios alojados en ellos, lo cual reintroduce centralización a nivel de comunidad. RSRC quita ese poder al "servidor del nodo".

**Nostr** popularizó el modelo de eventos firmados sobre relays voluntarios, con identidad como llave criptográfica. Ha demostrado que la moderación composable (suscripción a listas de bloqueo) escala socialmente. RSRC adopta esa filosofía pero con un protocolo de transporte propio en lugar de depender de relays opt-in.

**Bluesky** y el **AT Protocol** desarrollaron el modelo de moderación composable más sofisticado en producción, con etiquetas curadas por moderadores externos a los proveedores. Esa es una referencia directa para la capa de Libretas. Su limitación es que el resto del stack (servidores PDS, AppViews) sigue siendo centralizado en cada nodo de la federación.

**Yggdrasil** demuestra cómo construir un overlay network con enrutamiento inteligente sin coordinación central. Su algoritmo de enrutamiento es relevante para la capa de Protocolo de RSRC.

**WebRTC** es el estándar industrial para audio y video peer-to-peer en navegadores. Es la base sobre la cual están construidos casi todos los servicios modernos de videollamada. RSRC aspira a ser su sucesor descentralizado en arquitectura — no compite por funcionalidad, complementa por modelo operativo. WebRTC sin servidores de señalización no funciona; RSRC opera sin servidores de señalización por diseño.

**Filecoin** y otros sistemas que requieren proof of behavior verificable son referencia directa para diseñar Proof of Relay. La adaptación a un contexto de tiempo real con costos computacionales mínimos es trabajo abierto.

**Tox** es la lección de qué evitar: un proyecto P2P puro que no pensó cuidadosamente NAT traversal, descubrimiento, ni heterogeneidad de nodos, y por tanto nunca escaló más allá de uso de nicho.

**SCION** y **Named Data Networking (NDN)** son intentos académicos de redefinir capas más profundas de la pila de red. RSRC opera por encima de la capa de transporte existente, no la reemplaza, pero comparte la ambición de repensar fundamentalmente cómo funciona la red.

Lo que RSRC propone que no existe en ninguno de los proyectos anteriores es **la separación explícita de cinco capas independientes y composables, con la GUI como capa distinta de política suave**. Esa separación no es una mejora incremental sobre los modelos existentes — es una arquitectura diferente.

---

## 11. Problemas abiertos

Esta sección lista honestamente los problemas que el diseño actual **no resuelve**. Son trabajo abierto de investigación e ingeniería, no detalles a pulir antes de implementar.

**Verificación robusta de Proof of Relay**. La fórmula preliminar descrita en 3.13 es vulnerable a colusión entre nodos cooperantes que firman relays falsos entre ellos para inflar mutuamente sus scores. Necesita revisión criptográfica seria. Hay precedentes en literatura académica pero ninguno se adapta directamente al caso de tiempo real con costos computacionales bajos.

**Selección anti-eclipse**. La diversidad forzada en selección de relays requiere métricas (geolocalización aproximada, sistema autónomo IP, antigüedad) que son falsificables hasta cierto punto por atacantes determinados. Las contramedidas existen pero ninguna es perfecta.

**Móviles en background**. iOS y Android matan agresivamente procesos de red en segundo plano. ¿Cómo mantiene un usuario de móvil su identidad y reputación si el daemon solo se ejecuta cuando la app está en primer plano? Las opciones son: aceptar uptime intermitente como característica del móvil, delegar a un nodo donante asociado al usuario, o usar mecanismos de notificación push para despertar el daemon ocasionalmente.

**Recuperación de canal después de despoblamiento**. Si un nodo persistente termina con cero usuarios y semanas después alguien quiere "reabrirlo", ¿cómo se recupera el estado anterior si los CRDTs eran amnésicos? Las opciones son: aceptar que la recuperación significa empezar de cero, ofrecer snapshots opt-in que algunos participantes guardan voluntariamente, o anclar el estado a nodos donantes que persisten. Cada opción tiene implicaciones para privacidad y para la simplicidad del modelo.

**Bootstrap robusto sin centralización suave**. Como se discutió en 4.5, los nodos semilla bien conocidos son una forma de centralización suave. Hay alternativas (mDNS local, peer exchange con instancias previas, hashes compartidos fuera de banda) pero ninguna cubre el caso del usuario completamente nuevo en una red completamente desconocida. Este es un problema fundamental de toda red descentralizada y no tiene solución limpia.

**Resistencia legal a largo plazo del modelo "protocolo abierto"**. Diferentes jurisdicciones están endureciendo regulaciones sobre comunicaciones cifradas. La defensa "somos solo un protocolo" tiene límites prácticos, especialmente para los mantenedores principales. La estrategia es disolver responsabilidad entre las capas (sección 6.5), pero esa disolución no es absoluta.

**Métricas de salud de la red sin centralización**. ¿Cómo sabemos colectivamente si la red está sana? La telemetría implica datos compartidos que pueden ser desanonimizados. Hay tradeoffs entre observabilidad y privacidad que el diseño actual no resuelve plenamente.

**Convergencia de estado en libretas con multi-firma**. Cuando una libreta está firmada por M de N mantenedores y los mantenedores no están de acuerdo, ¿qué versión es canónica? Los algoritmos de consenso existen pero introducen latencia. El balance entre latencia y autoridad clara para libretas es trabajo abierto.

**Diferenciación entre tráfico legítimo y abuso a escala**. Cuando millones de paquetes circulan por un nodo de adoptante institucional, distinguir entre tráfico legítimo y ataques de denegación de servicio no es trivial sin sacrificar privacidad o sin introducir mecanismos de filtrado que pueden ser cooptados.

Estos problemas se atacarán iterativamente a medida que el diseño madure. La estrategia explícita es **describir el problema honestamente y avanzar**, no esperar a una versión teórica perfecta.

---

## 12. Glosario

**CRDT** (Conflict-free Replicated Data Type) — estructura de datos que converge automáticamente entre múltiples réplicas sin necesidad de coordinación central. Usado para estado de sub-canal en RSRC.

**DAG** (Directed Acyclic Graph) — grafo dirigido sin ciclos. RSRC usa "DAG amnésico" para denotar un flujo de datos validado temporalmente que no persiste.

**DHT** (Distributed Hash Table) — tabla hash distribuida entre muchos nodos, donde cada nodo guarda solo una porción del espacio de claves. Usado en RSRC para descubrimiento de pares y reputación.

**Ed25519** — esquema de firma criptográfica de curva elíptica usado para identidades en RSRC.

**FEC** (Forward Error Correction) — codificación con redundancia que permite reconstruir datos perdidos sin retransmisión.

**GUI** (Graphical User Interface) — en RSRC, cualquier aplicación que consume el protocolo y lo presenta a un usuario. Constituye la capa 4 del modelo.

**Hole punching** — técnica para establecer conexión directa entre dos nodos detrás de NATs distintos mediante coordinación con un tercer nodo.

**Kademlia** — algoritmo de DHT basado en proximidad XOR entre claves, ampliamente usado en sistemas P2P.

**Libreta** — archivo firmado criptográficamente que describe reglas, bloqueos o reputación. Constituye la capa 3 del modelo de RSRC.

**MASQUE** — protocolo (RFC 9298) para tunelizar UDP sobre HTTP/3, haciendo que el tráfico parezca HTTPS normal.

**Multipath asimétrico** — técnica de transmisión donde fragmentos de un mismo paquete viajan por rutas distintas y se reconstruyen en el receptor.

**Nodo** — punto de encuentro identificado por un hash criptográfico. Constituye la capa 2 del modelo de RSRC. No es un servidor.

**Opus** — códec de audio de baja latencia usado para voz en RSRC.

**PeerID** — identificador único de un nodo, derivado del hash de su llave pública.

**Proof of Relay (PoR)** — demostración criptográfica de que un nodo retransmitió correctamente paquetes ajenos. Base de la reputación en RSRC.

**Pub/Sub** (Publicación-Suscripción) — patrón de mensajería donde emisores etiquetan mensajes con tópicos y los suscriptores reciben mensajes según los tópicos a los que se suscribieron.

**QUIC** — protocolo de transporte sobre UDP con cifrado TLS 1.3 integrado y multiplexación sin head-of-line blocking. Base del transporte de RSRC.

**Sub-canal** — agrupación efímera dentro de un canal de un nodo, típicamente creada por usuarios para conversaciones específicas.

**Sybil attack** — ataque en el que un actor crea múltiples identidades falsas para obtener influencia desproporcionada en la red.

**Telemetría Gossip** — propagación pasiva de metadatos de estado entre nodos vecinos, embebida en paquetes regulares.

---

*Este documento describe un diseño en desarrollo. Espera revisiones a medida que el modelo madure y se exponga a escrutinio público.*
