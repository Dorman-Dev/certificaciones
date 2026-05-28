# Como agregar un certificado nuevo

## 1. Descarga el PDF desde Platzi

En tu perfil: https://platzi.com/p/sanchezdilan413/

## 2. Mueve el PDF a la carpeta correcta

| Si el curso es de... | Carpeta |
|---|---|
| Backend, Python, bases de datos | `backend/` |
| Linux, servidores, redes, terminal | `linux-devops/` |
| Matemáticas, Data Science, IA | `data-science-ia/` |
| Fundamentos, Excel, Git, etc. | `fundamentos/` |

```bash
mv ~/Descargas/diploma-nombre-del-curso.pdf ~/Dilan/certificaciones/backend/
```

## 3. Actualiza la tabla en README.md

Abre `README.md` y agrega una fila nueva en la tabla siguiendo el formato:

```
| Nombre del curso | `categoria` | YYYY-MM-DD | [PDF](categoria/diploma-nombre.pdf) |
```

Ordenado por fecha descendente (el mas reciente arriba).

## 4. Sube los cambios

```bash
cd ~/Dilan/certificaciones
git add .
git commit -m "feat: agrega certificado de [nombre del curso]"
git push
```

Listo, ya aparece en https://github.com/Dorman-Dev/certificaciones
