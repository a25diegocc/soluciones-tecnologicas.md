# Estudio de soluciones tecnológicas - Noroeste Diseño S.L.

## 1. Introducción
En este documento se analizan y comparan distintas alternativas tecnológicas para montar la infraestructura de **Noroeste Diseño S.L.**, buscando soluciones gratuitas (código abierto), fáciles de mantener y que cubran las necesidades de trabajo en red y teletrabajo del estudio[cite: 1].

---

## 2. Investigación y comparación de alternativas

### Almacenamiento centralizado de documentos
* **Samba (SMB):** Servidor de archivos en red local. Muy rápido para mover archivos pesados de diseño dentro de la oficina y se integra directo con Windows. No tiene acceso web nativo. ([Web oficial](https://www.samba.org/))[cite: 2]
* **Nextcloud:** Nube privada con acceso web, app móvil y enlaces para compartir archivos con clientes. Consume más recursos que Samba y requiere servidor web y base de datos. ([Web oficial](https://nextcloud.com/))[cite: 2]

| Característica | Samba | Nextcloud |
| :--- | :--- | :--- |
| **Finalidad** | Compartir archivos en red local[cite: 2] | Nube privada y colaboración[cite: 2] |
| **Licencia** | Software libre (GPL)[cite: 2] | Código abierto (AGPL)[cite: 2] |
| **Acceso web** | No[cite: 2] | Sí[cite: 2] |
| **Recursos / Complejidad** | Bajos / Media[cite: 2] | Medios / Media-Alta[cite: 2] |

---

### Gestión de usuarios y permisos
* **Samba AD DC:** Controlador de dominio libre compatible con Active Directory. Permite unir equipos Windows al dominio, gestionar usuarios y permisos por carpetas sin pagar licencias de Windows Server. ([Web oficial](https://wiki.samba.org/))
* **OpenLDAP:** Directorio ligero para centralizar usuarios y contraseñas. Muy estable y consume poquísimo, pero no gestiona equipos Windows ni políticas de grupo de forma nativa. ([Web oficial](https://www.openldap.org/))

| Característica | Samba AD DC | OpenLDAP |
| :--- | :--- | :--- |
| **Finalidad** | Controlador de dominio completo | Directorio de usuarios LDAP |
| **Licencia** | Software libre (GPL) | Código abierto |
| **Integración Windows** | Nativa (dominio y permisos) | Limitada |
| **Complejidad** | Media-Alta | Media-Alta |

---

### Copias de seguridad automatizadas
* **BorgBackup:** Herramienta de backup por consola (automatizable con *cron* o *borgmatic*). Comprime, cifra y deduplica los datos, ahorrando mucho espacio cuando se modifican archivos grandes. ([Web oficial](https://www.borgbackup.org/))
* **UrBackup:** Sistema cliente-servidor con interfaz web muy sencilla. Permite hacer copias de archivos e imágenes completas de los PCs. Ocupa más espacio si no se usa ZFS/Btrfs. ([Web oficial](https://www.urbackup.org/))

| Característica | BorgBackup | UrBackup |
| :--- | :--- | :--- |
| **Finalidad** | Backups cifrados y deduplicados | Copias de archivos e imágenes PC |
| **Licencia** | Código abierto (BSD) | Código abierto (AGPL) |
| **Interfaz** | Terminal / YAML | Panel web |
| **Complejidad** | Media | Baja |

---

### Acceso remoto seguro
* **WireGuard:** VPN moderna, muy rápida y ligera (integrada en el kernel de Linux). Ideal para trabajar desde fuera con archivos pesados sin perder velocidad. ([Web oficial](https://www.wireguard.com/))
* **OpenVPN:** VPN clásica basada en certificados SSL/TLS. Muy compatible con todo y permite validar usuarios contra LDAP, pero es más lenta y pesada de configurar. ([Web oficial](https://openvpn.net/))

| Característica | WireGuard | OpenVPN |
| :--- | :--- | :--- |
| **Finalidad** | Túnel VPN de alto rendimiento | Túnel VPN tradicional SSL |
| **Licencia** | Software libre (GPL) | Software libre (GPL) |
| **Velocidad** | Muy alta | Media |
| **Complejidad** | Baja-Media | Media-Alta |

---

### Monitorización de sistemas y servicios
* **Zabbix:** Sistema todo-en-uno para vigilar servidores, espacio en disco, CPU y servicios, con alertas por correo o Telegram. ([Web oficial](https://www.zabbix.com/))
* **Prometheus + Grafana:** Stack modular donde Prometheus recoge métricas y Grafana crea gráficas muy visuales. Más complejo de montar porque son varios servicios separados. ([Web oficial](https://prometheus.io/))

| Característica | Zabbix | Prometheus + Grafana |
| :--- | :--- | :--- |
| **Finalidad** | Monitorización integral y alertas | Métricas y paneles visuales |
| **Licencia** | Código abierto (AGPL) | Código abierto (Apache 2.0) |
| **Arquitectura** | Todo en uno | Varios componentes separados |
| **Complejidad** | Media | Media-Alta |

---

## 3. Selección de tecnologías y justificación
* **Almacenamiento (Samba + Nextcloud):** Uso **Samba** para que los diseñadores trabajen rápido en local con archivos pesados, y **Nextcloud** conectado a las carpetas compartidas para acceder desde el navegador o pasar archivos a clientes[cite: 2].
* **Usuarios y permisos (Samba AD DC):** Es la mejor opción para gestionar los usuarios, grupos y permisos de los equipos Windows del estudio sin gastar dinero en licencias.
* **Copias de seguridad (BorgBackup):** Al manejar archivos de diseño pesados que cambian cada día, su deduplicación ahorra muchísimo disco y deja las copias cifradas automáticamente.
* **Acceso remoto (WireGuard):** Para teletrabajar con proyectos grandes hace falta máxima velocidad y poca latencia, justo donde WireGuard gana por goleada.
* **Monitorización (Zabbix):** Viene todo integrado en una sola herramienta, es fácil de configurar con plantillas y avisa rápido si se llena el disco duro.

---

## 4. Propuesta tecnológica global

| Ámbito | Tecnología elegida | Finalidad | Requisitos que cubre |
| :--- | :--- | :--- | :--- |
| **Almacenamiento** | Samba + Nextcloud | Compartición local y acceso web[cite: 2] | Rendimiento con archivos pesados y acceso externo[cite: 2] |
| **Usuarios y permisos** | Samba AD DC | Control de dominio y ACLs | Gestión centralizada de cuentas y permisos por departamento |
| **Copias de seguridad** | BorgBackup | Backups diarios automáticos | Protección ante fallos o borrados y ahorro de espacio |
| **Acceso remoto** | WireGuard | VPN rápida y cifrada | Teletrabajo seguro desde fuera de la oficina |
| **Monitorización** | Zabbix | Vigilancia de servidor y discos | Prevención de caídas y control de espacio disponible |

### Integración de la infraestructura
Todas estas herramientas funcionan sobre servidores Linux y se conectan entre sí sin problemas:
* **Samba AD DC** centraliza los usuarios para que tanto las carpetas de **Samba** como el acceso web de **Nextcloud** (vía LDAP) usen las mismas credenciales.
* **Nextcloud** puede montar las carpetas de **Samba** como almacenamiento externo para ver los mismos archivos desde la web o desde el PC[cite: 2].
* Al conectarse por **WireGuard**, el trabajador entra en la red local de la oficina y accede a las unidades de red igual que en presencial.
* **BorgBackup** hace copia diaria de los datos de Samba/Nextcloud y de la configuración del dominio, mientras **Zabbix** vigila que todos los servicios estén activos y que quede espacio libre en disco.