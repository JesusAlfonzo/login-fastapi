# 1. Usar una imagen oficial y ligera
FROM python:3.11-slim

# 2. Evitar que Python genere archivos .pyc y forzar la salida por consola sin buffer
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# 3. Establecer el directorio de trabajo dentro del contenedor
WORKDIR /app

# 4. Copiar SOLO el archivo de dependencias primero (Estrategia de caché)
COPY requirements.txt .

# 5. Instalar las dependencias
RUN pip install --no-cache-dir -r requirements.txt

# 6. Copiar el resto del código fuente
COPY . .

# 7. Exponer el puerto
EXPOSE 8000

# 8. El comando por defecto (Modo producción)
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]