# CheckUser-PHP
Checkuser
# Clonar tu repo vacío
git clone https://github.com/TU-USUARIO/CheckUser-PHP.git
cd CheckUser-PHP

# Crear archivos
nano install.sh
# (pegás el contenido del instalador que te pasé y guardás con CTRL+O + ENTER + CTRL+X)

nano checkuser.php
# (pegás el contenido del checkuser.php y guardás igual)

# Dar permisos al instalador
chmod +x install.sh

# Subir a GitHub
git add .
git commit -m "CheckUser VPS inicial"
git push origin main
