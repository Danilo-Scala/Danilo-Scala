<p align="center">
  <img src="asset/title-screen.svg" alt="Danilo Scala — Junior Full-Stack Developer" width="100%">
</p>

## Ciao, sono Danilo

Laureato in Scienze e Tecnologie Informatiche all'Università Federico II di Napoli e sviluppatore full-stack junior. Lavoro su backend in Kotlin/Spring Boot e Node.js, app Android con Jetpack Compose e web app in React; con la tesi ho lavorato anche su computer vision e modelli visivo-linguistici in Python.

- **Studio:** laurea triennale in Scienze e Tecnologie Informatiche alla Federico II, conseguita a dicembre 2026 con una tesi sui knowledge graph da video.
- **Cerco:** una prima esperienza come sviluppatore junior in un team dove crescere su progetti reali.
- **Fuori dall'università:** coltivo la passione per lo sviluppo di videogiochi e sperimento con Unity, Unreal Engine e Godot.

## Progetti in evidenza

### Knowledge graph da video — Tesi di laurea

Tesi di laurea triennale, relatore prof. Bernardo Breve. Una pipeline in Python che, da un video qualsiasi e senza annotazioni, costruisce il knowledge graph della scena: la persona, gli oggetti e le relazioni fra loro (dove si trova un oggetto rispetto alla persona, se la persona lo guarda, se lo tocca).

Si avvia con un solo comando e lavora in sei fasi:

1. estrae i fotogrammi dal video;
2. rileva gli oggetti a vocabolario aperto con YOLOE e la posa della persona;
3. assegna un punteggio alle relazioni con una rete ispirata a RS-Net, addestrata in PyTorch;
4. fa descrivere ogni fotogramma a un modello linguistico locale, con Ollama;
5. fa scegliere gli oggetti dell'azione e le loro relazioni al modello visivo-linguistico Qwen3-VL-4B, su Google Colab, con una catena di ragionamento da un fotogramma all'altro;
6. costruisce il grafo.

Sui video esterni la pipeline trova l'oggetto dell'azione nell'80% dei casi e mantiene circa il 90% della qualità delle relazioni che ottiene sul dataset Action Genome.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face%20Transformers-FFD21E?logo=huggingface&logoColor=black)
![Ultralytics YOLO](https://img.shields.io/badge/Ultralytics%20YOLO-111F68?logo=ultralytics&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=black)

### DietiEstates25 — Piattaforma immobiliare

Progetto universitario in team di 3 persone. Piattaforma per vendere, affittare e cercare casa, con tre tipi di utenza (amministratori, agenti e clienti): ricerca con filtri o su mappa, offerte e controproposte, notifiche push. Ho lavorato sul backend REST e sull'app Android.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot%203-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase%20Cloud%20Messaging-FFCA28?logo=firebase&logoColor=black)

Repository: [backend REST](https://github.com/Danilo-Scala/dietiestates25-backend)

### Meme Museum — Web app full-stack

Progetto universitario individuale per il corso di Tecnologie Web. Community per condividere meme: registrazione, upload di immagini con tag, voti, commenti e meme del giorno. Una Single Page Application in React comunica con un'API REST in Node.js protetta da JWT.

![React](https://img.shields.io/badge/React%2019-20232A?logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express%205-000000?logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma%20ORM-2D3748?logo=prisma&logoColor=white)
![Cypress](https://img.shields.io/badge/Cypress-69D3A7?logo=cypress&logoColor=black)

Repository: [server](https://github.com/Danilo-Scala/mememuseum-server) · [client](https://github.com/Danilo-Scala/mememuseum-client)

## Competenze

**Linguaggi**

<img src="https://skillicons.dev/icons?i=kotlin,java,js,c,cpp,py" alt="Kotlin, Java, JavaScript, C, C++, Python">

**Backend**

<img src="https://skillicons.dev/icons?i=spring,nodejs,express" alt="Spring Boot, Node.js, Express">

API REST · Spring Security · JWT

**Frontend**

<img src="https://skillicons.dev/icons?i=react,tailwind,vite,html,css" alt="React, Tailwind CSS, Vite, HTML, CSS">

React Router · Axios

**Mobile**

<img src="https://skillicons.dev/icons?i=androidstudio,firebase" alt="Android Studio, Firebase">

Jetpack Compose · MVVM · Retrofit · OkHttp · Coroutines

**Database**

<img src="https://skillicons.dev/icons?i=postgres,redis,prisma" alt="PostgreSQL, Redis, Prisma">

SQL · Spring Data JPA

**Strumenti e test**

<img src="https://skillicons.dev/icons?i=git,github,docker,cypress" alt="Git, GitHub, Docker, Cypress">

SonarQube

**AI e computer vision**

<img src="https://skillicons.dev/icons?i=py,pytorch" alt="Python, PyTorch">

Hugging Face Transformers · Ultralytics YOLO · Ollama · Google Colab

**Game development**

<img src="https://skillicons.dev/icons?i=unity,unreal,godot" alt="Unity, Unreal Engine, Godot">

## Contatti

[![Email](https://img.shields.io/badge/scaladanilo96%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:scaladanilo96@gmail.com)

Napoli · Altri progetti nei miei [repository](https://github.com/Danilo-Scala?tab=repositories).
