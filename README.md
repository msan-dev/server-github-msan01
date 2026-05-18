# Projecte: Servidor nube GitHub i Apache
**Alumne:** msan01  
**Número de classe:** 01  

## Descripción del Proyecto
lo que hice en este proyecto fue crear y desplegar un servidor web Linux (Ubuntu) en la nube aprovechando GitHub Codespaces. El servidor monta dos sitios web en uno: una parte pública para todo el mundo y una privado que está blindado con contraseña para mantener los datos seguros. 

##Explicación de la Máquina Virtual Integrada (Codespace)
Un GitHub Codespace es una máquina virtual en Internet que funciona con Ubuntu. La gracia es que puedes programar todo directamente desde el navegador sin gastar ni un solo recurso de tu ordenador local. Al estar con github,no hacen falta configuraciones extrañas y el control de versiones se hace solo.

## Pasos basicos para poner en marcha el server

1. **Actualizar i instalar Apache:**
   ```bash
   sudo apt update && sudo apt install apache2 -y

