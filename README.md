# Redes-Final

## Link del Video
https://youtu.be/S9EgqTvAJyM


## Propósito

El propósito de este laboratorio del examen final, es poder comprender como un atacante puede ingresar en la sesión de la víctima sin la necesidad de credenciales o contraseñas, y también mostrar como ingresar las medidas de mitigación necesarias para que eso no suceda.

## Descripción de lo Implementado

Se implemento un Servidor web que fue vulnerable en un principio y luego se aplicaron mitigaciones para las vulnerabilidades que afectaban la seguridad, un switch para establecer la conexión Capa 2 y un router que se aseguraba de la conexión LAN, con un atacante infiltrado dentro de la misma. 

## Diagrama Lógico
<img width="2904" height="1892" alt="image" src="https://github.com/user-attachments/assets/e0f1a309-6beb-4949-87eb-9373822ef0e3" />


## Topologia
<img width="618" height="469" alt="image" src="https://github.com/user-attachments/assets/ba485fd0-c492-4e4f-828c-d33cabc2c26c" />


## Dispositivos utilizados
1. Atacante (KaliLinux)
2. Servidor Web
3. Router
4. Switch
5. Usuario (ubuntu)

## Direccionamiento IP
| Red | Equipo/Puerto | IP |
| :--- | :---: | ---: |
| LAN | Router gig0/1 | 192.8.63.1 |
| LAN | Switch Vlan1 | 192.8.63.2 |
| LAN | Web-Server e0/1 | 192.8.63.5 |
| LAN | Usuario e0/1 | 192.8.63.7 |
| LAN | Atacante eth1 | 192.8.63.10 |

## Conectividad
<img width="1309" height="566" alt="image" src="https://github.com/user-attachments/assets/4510434e-09e5-4502-a0fb-6de2a97757f8" />

<img width="831" height="479" alt="image" src="https://github.com/user-attachments/assets/1d3aee2d-7e51-47e5-8bd1-0dae14ee3444" />

## Puerto Espejo desde el switch, para que el atacante pueda capturar el tráfico de la sesión y las cookies. 

<img width="767" height="376" alt="image" src="https://github.com/user-attachments/assets/9efec665-0c1f-47bf-b2b9-1b17e6c4bbda" />

## Cookie capturada por el Atacante. Esta sera utilizada para poder ingresar con la sesion del usuario y asi no tener que utilizar credenciales.
<img width="978" height="660" alt="image" src="https://github.com/user-attachments/assets/95876b1c-96c5-429f-89a3-cdbcadf0ebb9" />

## Aplicación del Certificado SSL/TLS a la Aplicación web, para evitar http y tener https, tambien en la captura se ve los controles de secure (cifrar las cookies), y httponly (evitar inyeccion de scripts por http)
<img width="805" height="382" alt="image" src="https://github.com/user-attachments/assets/29e2f090-92bb-4b4a-97be-be986415001a" />

## Prohibición de ingreso a la web por http y auto redirigir a https

<img width="609" height="224" alt="image" src="https://github.com/user-attachments/assets/e8771ee1-9ffc-4a92-871e-40f4add578b4" />

## Usuario solo puede ingresar por https y si intenta por http lo redirige a https.
<img width="917" height="579" alt="image" src="https://github.com/user-attachments/assets/fca6e672-4a25-483f-bf77-80b2af0feb79" />



## Captura con la Cookie, la cual servirá para saltar la sesión y poder ingresar sin las credenciales

<img width="751" height="379" alt="image" src="https://github.com/user-attachments/assets/2df3c5c5-b5d6-4aa2-8384-7c30216e1763" />

## Captura de Intento de Sesión con la cookie, fallando por las medidas de mitigación, ya que el control aplica cifrado al mismo, y impidiendo que ingrese por la sesion anterior.
<img width="955" height="250" alt="image" src="https://github.com/user-attachments/assets/0d7dbc8b-c822-4d7a-ba2c-20f87a224471" />

## Trafico Cifrado evitando que no pueda obtener las cookie el atacante, debido al control secure aplicado en las medidas de mitigacion. 
<img width="992" height="607" alt="image" src="https://github.com/user-attachments/assets/81f85b9c-68bb-4ac1-98d4-ba20e5d39f66" />





