# Hack The Box Sherlock — Brutus (forense / Blue Team)

| | |
|---|---|
| Plataforma | Hack The Box, Sherlocks (DFIR) |
| Dificultad | Very Easy |
| Evidencias | `auth.log`, `wtmp`, `utmp.py` |
| Fecha | 04/11/2026 |
| Informe completo | [PDF](Informe_HTB_Brutus_Forense.pdf) |

## Escenario

Un servidor Confluence sufrió un ataque de fuerza bruta contra SSH. Con sus registros hay que reconstruir qué hizo el atacante.

## Metodología

El ZIP usa cifrado AES, así que `unzip` no sirve:

```bash
7z x Brutus.zip
```

IP con más intentos fallidos:

```bash
grep "Failed password" auth.log | grep -oE "from [0-9.]+" | sort | uniq -c | sort -nr
```

Logins correctos, sesiones, usuarios creados y comandos sudo:

```bash
grep "Accepted password" auth.log
```

```bash
grep -iE "session opened|New session" auth.log
```

```bash
grep -iE "useradd|new user|new group" auth.log
```

```bash
grep -i "COMMAND=" auth.log
```

Sesiones en `wtmp` (formato clásico; el `last` de Kali moderno usa SQLite y no lo abre):

```bash
python3 utmp.py wtmp
```

## Hallazgos

| # | Pregunta | Respuesta |
|---|---|---|
| 1 | IP de la fuerza bruta | `65.2.161.68` (48 fallos) |
| 2 | Cuenta comprometida | `root` |
| 3 | Login correcto (UTC) | 2024-03-06 06:31:40 |
| 4 | Sesión SSH del atacante | 37 |
| 5 | Usuario creado (persistencia) | `cyberjunkie` (UID 1002) |
| 6 | Técnica MITRE | T1136.001 Create Account: Local Account |
| 7 | Robo de credenciales | `/usr/bin/cat /etc/shadow` |
| 8 | Herramienta descargada | `linper.sh` (montysecurity/linper) |
| 9 | Fin de la sesión 37 (UTC) | 2024-03-06 06:37:24 |
| 10 | Duración de la sesión | ≈ 4 min 39 s |

**Ojo con las zonas horarias:** `utmp.py` mostraba la hora local (−05:00). Hubo que sumar 5 horas para pasar a UTC.

## Línea temporal (UTC)

| Hora | Evento |
|---|---|
| 06:19:54 | Login legítimo de root desde 203.101.190.9 (administrador) |
| hasta 06:31 | Ráfaga de fuerza bruta desde 65.2.161.68 |
| 06:31:40 | Primer acceso del atacante como root |
| 06:32:44 | Reconecta → sesión 37 |
| 06:34:18 | Crea el usuario `cyberjunkie` |
| 06:37:24 | Fin de la sesión 37 |
| 06:37:57 | `sudo cat /etc/shadow` |
| 06:39:38 | `sudo curl .../linper.sh` |

## MITRE ATT&CK

| Táctica | Técnica | ID |
|---|---|---|
| Acceso a credenciales | Brute Force | T1110 |
| Acceso inicial | Valid Accounts | T1078 |
| Persistencia | Create Account: Local Account | T1136.001 |
| Acceso a credenciales | OS Credential Dumping: /etc/shadow | T1003.008 |
| Command & Control | Ingress Tool Transfer | T1105 |

## Recomendaciones

- Aislar el host, borrar `cyberjunkie` y rotar todas las contraseñas.
- `PermitRootLogin no`, SSH solo con clave y MFA, `fail2ban`, no exponer SSH a Internet.
- Alertas por creación de usuarios y lecturas de `/etc/shadow`; logs centralizados (SIEM).

## Lo que aprendí

- Correlacionar fuentes: `auth.log` cuenta qué pasó y `wtmp` cuánto duró cada sesión.
- Distinguir accesos legítimos de maliciosos por IP, hora y fallos previos.
- Normalizar siempre a UTC.
