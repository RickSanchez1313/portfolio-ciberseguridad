# Portfolio de ciberseguridad — <TU NOMBRE Y APELLIDOS>

Hola, soy **<TU NOMBRE>**, de **<TU PAÍS>**. Estoy aprendiendo ciberseguridad ofensiva y defensiva (pentesting y análisis forense) en laboratorios propios y en plataformas legales como Hack The Box. Mi objetivo a corto plazo es la certificación **eJPT** y, después, PNPT y OSCP.

Aquí documento lo que voy aprendiendo: write-ups de retos ya retirados, guías que he escrito para mi laboratorio y mi plan de estudio.

| | |
|---|---|
| Hack The Box | <ENLACE A TU PERFIL PÚBLICO DE HTB> |
| LinkedIn / blog | <ENLACE (opcional)> |
| Contacto | <CORREO DE CONTACTO (opcional)> |

## Contenido

### Write-ups (Hack The Box)

| Reto | Tipo | Dificultad | Qué se aprende |
|---|---|---|---|
| [Meow](writeups/htb-meow/README.md) | Máquina (Starting Point) | Very Easy | Telnet sin cifrar y cuenta root sin contraseña |
| [Cap](writeups/htb-cap/README.md) | Máquina (retirada) | Easy | IDOR, análisis de pcap, reutilización de credenciales, Linux capabilities |
| [Brutus](writeups/htb-sherlock-brutus/README.md) | Sherlock (forense / Blue Team) | Very Easy | Análisis de `auth.log` y `wtmp`, línea temporal, MITRE ATT&CK, IOCs |

Informes completos en PDF: [Meow y Cap](writeups/Informe_HTB_Meow_Cap.pdf) · [Brutus](writeups/htb-sherlock-brutus/Informe_HTB_Brutus_Forense.pdf)

### Guías propias

| Documento | Descripción |
|---|---|
| [Guía resumida](guias/1_Guia_resumida.pdf) | Visión general de los 15 temas de mi laboratorio |
| [Manual extendido](guias/2_Manual_extendido.pdf) | Linux, redes, Nmap, OSINT, VPN, Tor, cifrado, DNS, VirtualBox, scripting, forense y pentest práctico |
| [Chuleta de comandos](guias/3_Chuleta_comandos.pdf) | Comandos verificados, por temas |
| [Herramientas de Kali](guias/4_Herramientas_Kali.pdf) | Ficha de cada herramienta que he instalado y probado |
| [Scripting para el laboratorio](guias/Guia_scripting_laboratorio.pdf) | 8 ejercicios de Bash y Python (ping sweep, escáner de puertos, hashes, logs) |
| [Herramientas clasificadas](guias/Herramientas_ciberseguridad_clasificadas.pdf) | 46 herramientas en 11 categorías |

### Plan de estudio

- [Roadmap de certificaciones](roadmap/README.md): eJPT → PNPT → OSCP+ → CRTO.

## Mi laboratorio

- Kali Linux, Ubuntu, Metasploitable2, Windows 11 y Whonix en VirtualBox, en una red aislada *solo anfitrión*.
- Las pruebas de ataque se hacen **solo** contra mis propias máquinas virtuales o contra plataformas que lo autorizan (Hack The Box, TryHackMe, OverTheWire).

## Aviso legal y ética

Todo el contenido es educativo. Solo publico write-ups de retos **retirados** o de Starting Point, como permiten las normas de Hack The Box; las flags están ocultas. Atacar sistemas sin autorización expresa es delito (en España, art. 197 bis del Código Penal).

## Cómo trabajo

Hago los ejercicios yo mismo en mi Kali y uso un asistente de IA (Claude) como instructor para resolver dudas y ayudarme a redactar y maquetar los informes.
