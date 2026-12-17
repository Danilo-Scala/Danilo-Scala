<p align="center">
  <img src="asset/title-screen.svg" alt="Danilo Scala — Junior Full-Stack Developer" width="100%">
</p>

## Hi, I'm Danilo

I have a BSc in Computer Science from the University of Naples Federico II and I am a junior full-stack developer. I work on backends in Kotlin/Spring Boot and Node.js, Android apps with Jetpack Compose and web apps in React; for my thesis I also worked on computer vision and vision-language models in Python.

- **Education:** BSc in Computer Science (Scienze e Tecnologie Informatiche) at Federico II, completed in December 2026 with a thesis on knowledge graphs from video.
- **Looking for:** a first job as a junior developer, in a team where I can grow on real projects.
- **Outside university:** I love game development and I experiment with Unity, Unreal Engine and Godot.

## Featured projects

### Knowledge graph from video — BSc thesis

My BSc thesis, supervised by Prof. Bernardo Breve. A Python pipeline that takes any video, with no annotations, and builds the knowledge graph of the scene: the person, the objects and the relations between them (where an object is relative to the person, whether the person is looking at it, whether they are touching it).

It starts with a single command and works in six stages:

1. extracts the frames from the video;
2. detects objects with open-vocabulary YOLOE, and the person's pose;
3. scores the relations with a network inspired by RS-Net, trained in PyTorch;
4. has a local language model describe each frame, through Ollama;
5. has the vision-language model Qwen3-VL-4B, on Google Colab, choose the objects involved in the action and their relations, with a chain of reasoning from one frame to the next;
6. builds the graph.

On videos from outside Action Genome, the pipeline finds the object of the action in 80% of cases and keeps about 90% of the relation quality it reaches on the Action Genome dataset.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face%20Transformers-FFD21E?logo=huggingface&logoColor=black)
![Ultralytics YOLO](https://img.shields.io/badge/Ultralytics%20YOLO-111F68?logo=ultralytics&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=black)

### DietiEstates25 — Real estate platform

University project in a team of 3. A platform to sell, rent and look for a home, with three kinds of users (administrators, agents and clients): search with filters or on a map, offers and counter-offers, push notifications. I worked on the REST backend and on the Android app.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot%203-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase%20Cloud%20Messaging-FFCA28?logo=firebase&logoColor=black)

Repository: [REST backend](https://github.com/Danilo-Scala/dietiestates25-backend)

### Meme Museum — Full-stack web app

Individual university project for the Web Technologies course. A community for sharing memes: sign-up, image upload with tags, votes, comments and a meme of the day. A single-page application in React talks to a REST API in Node.js protected by JWT.

![React](https://img.shields.io/badge/React%2019-20232A?logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express%205-000000?logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma%20ORM-2D3748?logo=prisma&logoColor=white)
![Cypress](https://img.shields.io/badge/Cypress-69D3A7?logo=cypress&logoColor=black)

Repositories: [server](https://github.com/Danilo-Scala/mememuseum-server) · [client](https://github.com/Danilo-Scala/mememuseum-client)

## Skills

**Languages**

<img src="https://skillicons.dev/icons?i=kotlin,java,js,c,cpp,py" alt="Kotlin, Java, JavaScript, C, C++, Python">

**Backend**

<img src="https://skillicons.dev/icons?i=spring,nodejs,express" alt="Spring Boot, Node.js, Express">

REST APIs · Spring Security · JWT

**Frontend**

<img src="https://skillicons.dev/icons?i=react,tailwind,vite,html,css" alt="React, Tailwind CSS, Vite, HTML, CSS">

React Router · Axios

**Mobile**

<img src="https://skillicons.dev/icons?i=androidstudio,firebase" alt="Android Studio, Firebase">

Jetpack Compose · MVVM · Retrofit · OkHttp · Coroutines

**Database**

<img src="https://skillicons.dev/icons?i=postgres,redis,prisma" alt="PostgreSQL, Redis, Prisma">

SQL · Spring Data JPA

**Tools and testing**

<img src="https://skillicons.dev/icons?i=git,github,docker,cypress" alt="Git, GitHub, Docker, Cypress">

SonarQube

**AI and computer vision**

<img src="https://skillicons.dev/icons?i=py,pytorch" alt="Python, PyTorch">

Hugging Face Transformers · Ultralytics YOLO · Ollama · Google Colab

**Game development**

<img src="https://skillicons.dev/icons?i=unity,unreal,godot" alt="Unity, Unreal Engine, Godot">

## Contact

[![Email](https://img.shields.io/badge/scaladanilo96%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:scaladanilo96@gmail.com)

Naples · More projects in my [repositories](https://github.com/Danilo-Scala?tab=repositories).
