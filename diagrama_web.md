# Diagrama de la web de Lunima Reformas

```mermaid
flowchart TD
    %% Partes comunes a todas las paginas
    CAB["Header común<br/>Inicio · Servicios · Proyectos · Logo · Sobre nosotros · Presupuesto<br/>(en móvil: logo + icono hamburguesa)"]
    PIE["Footer común<br/>Marca · Servicios · Empresa · Contacto · Aviso legal / Privacidad / Cookies"]
    CSS[["css/estilos.css"]]
    IMG[("img/ (webp y avif)")]

    CAB --> INICIO & SERV & PROY & NOS & CONT

    subgraph INICIO["index.html — Inicio"]
        direction TB
        I1["Portada<br/>h1: Reformamos tu hogar con elegancia y detalle<br/>Pedir presupuesto · Ver proyectos"]
        I2["Quiénes somos<br/>enlace: Conocer la empresa"]
        I3["Servicios<br/>lista de 6 servicios + foto reformas integrales"]
        I4["Proyectos destacados<br/>Cocina abierta en Chamberí · Baño principal en Retiro · Reforma integral en Chamberí"]
        I5["Cifras<br/>15 años · 340 obras · 18 profesionales · 96 %"]
        I6["Llamada: ¿Hablamos de tu reforma?"]
        I1 --> I2 --> I3 --> I4 --> I5 --> I6
    end

    subgraph SERV["servicios.html — Servicios"]
        direction TB
        S1["Título: Servicios"]
        S2["5 tarjetas<br/>Reformas integrales · Cocinas · Baños · Albañilería · Pintura, suelos y carpintería"]
        S3["Cómo trabajamos<br/>1 Visita · 2 Presupuesto · 3 Ejecución · 4 Entrega"]
        S4["Llamada: ¿Hablamos de tu reforma?"]
        S1 --> S2 --> S3 --> S4
    end

    subgraph PROY["proyectos.html — Proyectos"]
        direction TB
        P1["Título: Proyectos"]
        P2["Proyecto destacado<br/>Reforma integral en Chamberí<br/>antes / después + ficha técnica"]
        P3["Filtros + rejilla de 6 proyectos<br/>Chamberí · Retiro · Las Rozas · Arganzuela · Tetuán · Pozuelo"]
        P4["Llamada: ¿Hablamos de tu reforma?"]
        P1 --> P2 --> P3 --> P4
    end

    subgraph NOS["sobre_nosotros.html — Sobre nosotros"]
        direction TB
        N1["Título + foto del equipo"]
        N2["Nuestra historia"]
        N3["Cifras"]
        N4["Trayectoria<br/>2011 · 2015 · 2019 · 2024"]
        N1 --> N2 --> N3 --> N4
    end

    subgraph CONT["contacto.html — Contacto"]
        direction TB
        C1["Título: Contacto"]
        C2["Tarjeta de contacto<br/>Teléfono · Correo · Horario · Dirección"]
        C3["Formulario de presupuesto<br/>datos · tipo de vivienda · privacidad · enviar"]
        C1 --> C2 --> C3
    end

    %% Enlaces entre paginas desde los botones
    I1 -- Pedir presupuesto --> CONT
    I1 -- Ver proyectos --> PROY
    I2 -- Conocer la empresa --> NOS
    I3 -- Ver todos los servicios --> SERV
    I4 -- Ver todos los proyectos --> PROY
    I6 & S4 & P4 -- Pedir presupuesto --> CONT

    INICIO & SERV & PROY & NOS & CONT --> PIE
    CSS -.-> CAB
    IMG -.-> CAB
```
