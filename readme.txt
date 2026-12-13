1. Descargar las siguientes tecnologías 
Instalar Java JDK 17 y Apache JMeter 5.6.3.
2. Verificar las instalaciones con los siguientes comandos:
-java -version
-jmeter -v
3. Ejecutar el comando de acuerdo a la ruta de carpetas que se genere los reportes 
-jmeter -n -t scripts/login_performance.jmx -l results/login.jtl -e -o reports/login
