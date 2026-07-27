# Writeup — Reconocimiento de Red con Nmap y Zenmap

**Autor:** Alexon Cordero Guzmán
**Herramientas:** nslookup, ping, tracert, Nmap / Zenmap
**Objetivo:** Práctica de reconocimiento de red (network recon) contra un host de pruebas autorizado, identificando puertos abiertos, servicios, versiones y sistema operativo mediante herramientas de línea de comandos y la interfaz gráfica Zenmap.

**Contexto:** Laboratorio guiado de IBM SkillsBuild ("Ciberseguridad: a la ofensiva"), realizado como parte de mi transición hacia Cybersecurity / SOC Analyst.

---

## Host objetivo

`scanme.nmap.org` — servidor de pruebas oficial del proyecto Nmap, dejado abierto intencionalmente para que la comunidad practique escaneo de forma legal y autorizada.

---

## Fase 1 — Resolución DNS (nslookup)

Comando:
```
nslookup scanme.nmap.org
```

Resultado:
```
Server:   modem
Address:  192.168.0.1

Non-authoritative answer:
Name:     scanme.nmap.org
Addresses: 2600:3c01::f03c:91ff:fe18:bb2f
           45.33.32.156
```

**Hallazgo:** el dominio resuelve a la IPv4 `45.33.32.156` y a una dirección IPv6. Esta IP fue el objetivo del resto del laboratorio.

---

## Fase 2 — Prueba de conectividad (ping)

Comando:
```
ping 45.33.32.156
```

Resultado:
```
4 paquetes enviados, 4 recibidos, 0% de pérdida
Mínimo = 21ms, Máximo = 25ms, Promedio = 22ms
TTL = 53
```

**Hallazgo:** el host está activo (up) y responde con baja latencia. El TTL de 53 es consistente con un host Linux.

---

## Fase 3 — Traceroute (tracert)

Comando:
```
tracert 45.33.32.156
```

Resultado: 14 saltos hasta el destino, pasando por mi módem local, la red de Qwest/CenturyLink, Level3, y finalmente la red de Akamai antes de llegar al host. Tres saltos (4, 11-13) mostraron "Request timed out" — normal, ya que algunos routers intermedios no responden a ICMP aunque el paquete sí continúa su recorrido.

---

## Fase 4 — Escaneo con Zenmap (interfaz gráfica de Nmap)

### 4.1 Quick Scan
Comando equivalente: `nmap -T4 -F scanme.nmap.org`
Duración: 8.47 segundos

| Puerto | Estado | Servicio |
|--------|--------|----------|
| 22/tcp | open | ssh |
| 25/tcp | filtered | smtp |
| 80/tcp | open | http |

### 4.2 Intense Scan
Comando equivalente: `nmap -T4 -A -v scanme.nmap.org`
Duración: 33.34 segundos | Paquetes: 1069 enviados / 1042 recibidos

| Puerto | Estado | Servicio | Versión |
|--------|--------|----------|---------|
| 22/tcp | open | ssh | OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 |
| 25/tcp | filtered | smtp | — |
| 80/tcp | open | http | Apache httpd 2.4.7 (Ubuntu) |
| 5431/tcp | filtered | park-agent | — |
| 9929/tcp | open | nping-echo | Nping echo |
| 31337/tcp | open | tcpwrapped | — |

**Detalles adicionales detectados:**
- Sistema operativo: Linux 5.0 – 5.4 (Device type: general purpose)
- Página web del puerto 80: título "Go ahead and ScanMe!", servidor Apache/2.4.7 (Ubuntu)
- Hostkeys SSH: DSA, RSA, ECDSA, ED25519
- Network Distance: 14 saltos
- Uptime estimado: 8.765 días
- TCP Sequence Prediction: Difficulty=261 ("Good luck!")

---

## Interpretación: abierto vs. cerrado vs. filtrado

Un punto clave que trabajé en este laboratorio es la diferencia entre los tres estados de un puerto:

- **Abierto (open):** el host responde activamente confirmando que hay un servicio escuchando ahí (ej. puerto 80 con Apache).
- **Cerrado (closed):** el host responde, pero indica que no hay ningún servicio en ese puerto.
- **Filtrado (filtered):** no hay respuesta en absoluto — generalmente porque un firewall está bloqueando el tráfico silenciosamente (ej. puertos 25 y 5431 en este escaneo).

**Aplicación práctica para auditorías:** en un entorno empresarial real, el objetivo de una auditoría de seguridad no es que todos los puertos estén cerrados, sino que **solo los puertos necesarios para el negocio estén abiertos** (ej. 80/443 si hay un servicio web público), y que todo lo demás esté cerrado o filtrado. Un puerto abierto sin justificación de negocio, o corriendo software desactualizado, es un hallazgo de seguridad que debe reportarse y remediarse.

---

## Conclusión

Este ejercicio cubrió el flujo completo de reconocimiento de red: resolución de nombres, prueba de conectividad, mapeo de ruta de red, y escaneo de puertos/servicios con distintos niveles de profundidad (rápido vs. intenso). Es la base de cualquier auditoría de seguridad o análisis inicial que haría un SOC Analyst o pentester antes de profundizar en vulnerabilidades específicas.

**Próximos pasos:** analizar las versiones de software detectadas (OpenSSH 6.6.1p1, Apache 2.4.7) contra bases de datos de CVEs conocidas para identificar posibles vulnerabilidades explotables — esto entraría ya en fase de análisis de vulnerabilidades, más allá del reconocimiento puro.
