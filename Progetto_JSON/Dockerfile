FROM ubuntu:22.04

# Installa Qt6 e dipendenze
RUN apt-get update && apt-get install -y \
    qt6-base-dev \
    qt6-base-dev-tools \
    build-essential \
    libxcb-xinerama0 \
    libxcb-cursor0 \
    libxcb-icccm4 \
    libxcb-image0 \
    libxcb-keysyms1 \
    libxcb-render-util0 \
    libxkbcommon-x11-0 \
    libxcb-xinput0 \
    libx11-xcb1 \
    libgl1-mesa-glx \
    libglib2.0-0 \
    libxrender1 \
    libsm6 \
    libxext6 \
    && rm -rf /var/lib/apt/lists/*

# Crea cartella di lavoro
WORKDIR /app

# Copia TUTTO il progetto (compreso dati.json)
COPY . .

# Compila (assumendo che usi qmake)
RUN qmake6 && make

# Punto di ingresso
CMD ["./biblioteca_virtuale"]
