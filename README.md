<picture>
  <source media="(max-width: 600px)" srcset="img/header-m.webp">
  <img src="img/header.webp" width="100%" alt="Haroldo Vivallo. Software engineer, MSc in Artificial Intelligence. CTO at DentRead.">
</picture>

I lead technology at [DentRead](https://dentread.app), where we build software that reads dental X-rays, with support from public funding programs in Chile. I've spent several years building and maintaining production systems for the public and private sectors. I also develop my own products from Santiago, Chile.

[hvivallo.com](https://hvivallo.com) · [LinkedIn](https://www.linkedin.com/in/haroldo-vivallo) · [dentread.app](https://dentread.app) · [dentistavirtual.cl](https://www.dentistavirtual.cl)

## Selected work

### DentRead

<a href="https://dentread.app"><img src="img/dentread.webp" align="right" width="30%" alt="A bitewing X-ray next to the same image with enamel, dentin, pulp, fillings and a possible cavity coloured"></a>

Dental X-ray analysis for clinics · CTO · [dentread.app](https://dentread.app)

Early cavities are easy to miss on an X-ray. DentRead separates each structure in the image and colours it, so the dentist sees sooner where to look.

- The clinic uploads a bitewing X-ray, the type that shows upper and lower crowns in one image.
- The model marks enamel, dentin, pulp, bone, fillings and possible cavities. It is trained on local data.
- The dentist compares the original with the marked version and makes the diagnosis.

<br clear="both">

### Dentista Virtual

<a href="https://www.dentistavirtual.cl"><img src="img/dentista-virtual.webp" align="right" width="30%" alt="A 3D view of a patient’s teeth, coloured by status, with a list of the three that need attention"></a>

A dental record that belongs to the patient · [dentistavirtual.cl](https://www.dentistavirtual.cl)

Each clinic keeps its own record, so patients rarely have their full history. Here they keep it themselves: what was done, on which tooth, when and at what price.

- Every tooth has its own history, and the 3D view shows which ones are treated, under observation or need attention.
- X-rays, treatments and quotes are organised on one timeline and explained in plain words with AI.
- Dentists with a verified professional licence answer by message or video call. This is guidance and does not replace a visit to the clinic.

<br clear="both">

### Recorre Chile

<a href="https://recorrechile.cl"><img src="img/recorre-chile.webp" align="right" width="30%" alt="Four places in the 3D model of Santiago: La Moneda, Costanera Center, Cerro San Cristóbal and Nueva York street"></a>

Chilean cities in the browser · [recorrechile.cl](https://recorrechile.cl)

A 3D model of Santiago to explore by bike, by metro or from the air, with nothing to install.

- It has 168,665 buildings, 245,350 trees and 41,914 street segments, built from open data and drawn with WebGL.
- Valparaíso, Concepción and Antofagasta are in preparation.

<br clear="both">

### Autovideo

<img src="img/autovideo.webp" align="right" width="30%" alt="The approval screen: video, thumbnail, title options, description and publishing date">

Several video channels, managed from one place · Private access

It covers the full path of a video: idea, script, thumbnail, calendar, publishing and metrics, for YouTube, Instagram and Facebook.

- An agent such as Claude Code connects through MCP. It uploads the file, writes the texts, makes the thumbnail and requests a date.
- Nothing is published until a person approves it. The image shows that step: approve, ask for changes or reject.
- New thumbnails follow the style of the ones that worked best on each channel.
- It runs on Cloudflare Workers.

<br clear="both">

### Softory

<img src="img/softory.webp" align="right" width="30%" alt="A chat with suggested changes next to the bakery website being edited">

Websites and systems for small businesses, made through a chat · In development

The owner describes the business and gets a working site. Later changes are requested by writing, as in the image: a new colour, a promotion or different opening hours.

- It also builds small tools, such as booking pages, calculators and live trivia.
- Owners can ask questions about their sales data in Spanish. The system writes the SQL, runs it as read-only and answers with a table and a chart.

<br clear="both">

### Brainmaxing

<a href="https://brainmaxing.app"><img src="img/brainmax.webp" align="right" width="30%" alt="Three lessons: inflation, black holes and chiaroscuro"></a>

An iPhone app for learning a bit of everything · In development · [brainmaxing.app](https://brainmaxing.app)

You choose from 24 subjects and get a short session each day. The website has a small demo to try.

- Each term starts with a simple idea and an everyday comparison.
- From there you can see why it happens, what it connects to and how to use it in a conversation.
- You can also practise out loud. Speech is transcribed on the phone and the audio is never sent anywhere.

<br clear="both">

<sub>The app screens are real and use sample data: the people, businesses, channels and numbers inside them are made up. The X-ray is a demonstration, not a diagnosis.</sub>

## Technology

Python, TypeScript, PostgreSQL, Docker, AWS and Cloudflare Workers.

I currently work on products where language models are part of the execution layer, and I'm studying ISO/IEC 42001 and AI governance.

Open source: [dotclaude](https://github.com/h4roldov/dotclaude), a Python toolkit to create, validate and audit Claude Code configuration.
