# UD02 - Práctica 3: Pila LAMP distribuida en AWS
## Dani Pérez
### ASIR 2

---

## 1. Introducción

He separado la pila LAMP en tres EC2 de AWS dentro de una VPC propia, en la región us-east-1:

- **dani-web** (10.20.1.10): Apache y PHP.
- **dani-db** (10.20.1.20): MySQL.
- **dani-admin** (10.20.1.30): Apache y Adminer.

La web y Adminer se conectan a MySQL por la IP privada de dani-db.

---

## 2. Red en AWS

Creé la VPC 10.20.0.0/16, una zona, una subred pública 10.20.1.0/24, sin subredes privadas, sin NAT Gateway y sin puntos de enlace.

![img](./img/1.png)

La tabla rtb-032de77abf6dc8084 es la principal que AWS crea con toda VPC; mi subred usa la otra.

![img](./img/2.png)

La ruta local (10.20.0.0/16) mantiene dentro de la VPC el tráfico entre mis máquinas, y la ruta 0.0.0.0/0 hacia el IGW es la que hace pública la subred.

### Grupos de seguridad

**dani-db-sg**: SSH desde mi IP y MySQL (3306) solo desde los grupos dani-web-sg y dani-admin-sg. El 3306 no está abierto a Internet.

![img](./img/4.png)

**dani-web-sg**: SSH y HTTP desde mi IP.

![img](./img/5.png)

**dani-admin-sg**: SSH y HTTP desde mi IP.

![img](./img/6.png)

---

## 3. Instancias EC2

Las tres con Ubuntu Server 24.04 LTS, t2.micro, clave vockey, subred pública con IP pública habilitada, 8 GiB, sin datos de usuario y la IP privada puesta a mano. Así lancé dani-web:

![img](./img/7.png)

![img](./img/8.png)

![img](./img/9.png)

![img](./img/10.png)

![img](./img/11.png)

![img](./img/30.png)

Las IP públicas cambian entre las dos capturas porque al detener y volver a arrancar las instancias AWS asigna otras. Las privadas se mantienen.

---

## 4. Conexión por SSH

Desde mi equipo:

```bash
chmod 400 labsuser.pem
ssh -i labsuser.pem ubuntu@IP_PUBLICA
```

El chmod 400 hace falta porque SSH no acepta una clave que puedan leer otros usuarios. En cada máquina comprobé dónde estaba con hostname e ip -br address:

![img](./img/12.png)

![img](./img/13.png)

![img](./img/14.png)

---

## 5. MySQL en dani-db (10.20.1.20)

```bash
sudo apt update
sudo apt install -y mysql-server
sudo systemctl enable --now mysql
sudo systemctl status mysql --no-pager
```

![img](./img/15.png)

Cambié bind-address en /etc/mysql/mysql.conf.d/mysqld.cnf para que MySQL escuche en la IP privada y no solo en 127.0.0.1:

![img](./img/16.png)

```bash
sudo systemctl restart mysql
sudo ss -lntp | grep ':3306 '
sudo mysql
```

![img](./img/17.png)

```sql
CREATE DATABASE alumnos_db CHARACTER SET utf8mb4;
USE alumnos_db;
CREATE TABLE alumnos (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(80) NOT NULL,
  edad INT NOT NULL
);
INSERT INTO alumnos (nombre, edad) VALUES
  ('Ana Demo', 20), ('Luis Demo', 21), ('Sara Demo', 22);

CREATE USER 'alumno_iaw'@'10.20.1.10' IDENTIFIED BY '********';
GRANT SELECT, INSERT ON alumnos_db.* TO 'alumno_iaw'@'10.20.1.10';

CREATE USER 'gestor_iaw'@'10.20.1.30' IDENTIFIED BY '********';
GRANT SELECT, INSERT, UPDATE, DELETE ON alumnos_db.* TO 'gestor_iaw'@'10.20.1.30';

SELECT * FROM alumnos;
SHOW GRANTS FOR 'alumno_iaw'@'10.20.1.10';
```

![img](./img/18.png)

La IP de cada usuario es la del cliente que puede conectarse: alumno_iaw solo desde la web y gestor_iaw solo desde Adminer. Cada uno tiene solo los permisos que necesita y ninguno es root.

---

## 6. Apache y PHP en dani-web (10.20.1.10)

```bash
sudo apt update
sudo apt install -y apache2 php libapache2-mod-php php-mysql mysql-client
sudo systemctl enable --now apache2
sudo systemctl restart apache2
sudo systemctl status apache2 
php -m | grep -E 'mysqli|pdo_mysql'
```

![img](./img/19.png)

Página personalizada en /var/www/html/index.html:

![img](./img/20.png)

Antes del PHP probé la conexión a MySQL desde la consola:

```bash
mysql -h 10.20.1.20 -u alumno_iaw -p alumnos_db
```

![img](./img/21.png)

![img](./img/22.png)

---

## 7. Aplicación PHP en dani-web

Los datos de conexión van en /etc/iaw/db.php, fuera de la carpeta web, para que Apache no pueda servirlos:

```bash
sudo nano /etc/iaw/db.php
sudo chown root:www-data /etc/iaw/db.php
sudo chmod 640 /etc/iaw/db.php
```

```php
<?php
return [
    'host' => '10.20.1.20',
    'db'   => 'alumnos_db',
    'user' => 'alumno_iaw',
    'pass' => '1234',
];
```

conexion.php:

```php
<?php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);
try {
    $cfg = require '/etc/iaw/db.php';
    $db = new mysqli($cfg['host'], $cfg['user'], $cfg['pass'], $cfg['db']);
    $db->set_charset('utf8mb4');
    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        $stmt = $db->prepare('INSERT INTO alumnos (nombre, edad) VALUES (?, ?)');
        $nombre = 'Prueba desde EC2 web';
        $edad = 20;
        $stmt->bind_param('si', $nombre, $edad);
        $stmt->execute();
        header('Location: conexion.php');
        exit;
    }
    $filas = $db->query('SELECT id, nombre, edad FROM alumnos ORDER BY id');
} catch (mysqli_sql_exception $e) {
    error_log($e->getMessage());
    http_response_code(500);
    exit('No se pudo acceder a la base de datos. Revisa el registro de Apache.');
}
?>
<!doctype html>
<html lang="es">
<meta charset="utf-8">
<title>LAMP distribuido en AWS</title>
<h1>Alumnos: MySQL en otra EC2</h1>
<form method="post"><button>Insertar registro de prueba</button></form>
<table border="1" cellpadding="6">
<tr><th>ID</th><th>Nombre</th><th>Edad</th></tr>
<?php foreach ($filas as $fila): ?>
<tr>
<?php foreach ($fila as $valor): ?>
<td><?= htmlspecialchars((string)$valor, ENT_QUOTES, 'UTF-8') ?></td>
<?php endforeach; ?>
</tr>
<?php endforeach; ?>
</table>
</html>
```

El botón envía un POST que inserta con una consulta preparada y redirige a GET, así recargar no vuelve a insertar.

![img](./img/23.png)

![img](./img/24.png)

---

## 8. Adminer en dani-admin (10.20.1.30)

```bash
sudo apt update
sudo apt install -y apache2 php libapache2-mod-php php-mysql curl
sudo curl -fL https://www.adminer.org/latest-mysql.php -o /var/www/html/adminer.php
sudo chmod 644 /var/www/html/adminer.php
sudo systemctl enable --now apache2
sudo systemctl restart apache2

```


Login con servidor 10.20.1.20 y el usuario gestor_iaw:

![img](./img/26.png)

---

## 9. Pruebas

Registro insertado desde PHP, visible en Adminer:

![img](./img/27.png)

Registro insertado desde Adminer:

![img](./img/28.png)

Y visible en PHP:

![img](./img/29.png)

Las dos interfaces, en máquinas distintas, leen y modifican la misma base de datos.

---

## FIN