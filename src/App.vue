<script setup lang="ts">
import js from '../assets/icons/js.png';
</script>

<template>
  <main id="barra-superior">
    <header>
      <h2>Portafolio de Jorge Barrios</h2>
    </header>
    <nav id="navegacion">
      <ul>
        <a class="elemnav" href="#sobre-mi">Sobre mí</a>
        <a class="elemnav" href="#habilidades">Habilidades</a>
        <a class="elemnav" href="#proyectos">Proyectos</a>
      </ul>
    </nav>
    
  </main>
  <div>
    <h1>> Hola, soy Jorge, puedo ser tu desarrollador...</h1>
    <p>
      Soy un desarrollador de software fullstack, con experiencia en el desarrollo de aplicaciones web 
      y conocimientos del ciclo de vida completo del desarrollo de software.
    </p>
  </div>

  <section id="sobre-mi">
    <div>
      <h2>Sobre mí</h2>
      <p>
        Actualmente, soy un estudiante de ingeniería de software de la Universidad Veracruzana. Tengo aproximadamente, dos años 
        de experiencia "real" en el desarrollo de software, y he trabajado en varios proyectos académicos para actividades escolares 
        y proyectos externos/profesionales. He desarrollado conocimientos y habilidades en una variedad de tecnologías, principalmente 
        para desarrollo web.
        He trabajado en proyectos para eventos como ferias de emprendimiento locales y regionales, hasta desarrollar un sistema de
        gestión de inventarios para una empresa local, además de apoyar en el desarrollo de sistemas internos del ayuntamiento de mi ciudad. 
      </p>
    </div>
  </section>
  <section id="habilidades">
    <div>
      <h2>Habilidades técnicas</h2>
      <ul id="stack">
        <li class="tech">
          <img class="tech-icons" src="../assets/icons/code.png" alt="HTML">
          <span>HTML/CSS</span>
        </li>
        <li class="tech">
          <img class="tech-icons" src="../assets/icons/js.png" alt="JavaScript/TypeScript">
          <span>JavaScript/TypeScript</span>
        </li>
        <li class="tech">
          <img class="tech-icons" src="../assets/icons/java.png" alt="Java">
          <span>Java</span>
        </li>
        <li class="tech">
          <img class="tech-icons" src="../assets/icons/c-sharp.png" alt="C#">
          <span>C#</span>
        </li>
        <li class="tech">
          <img class="tech-icons" src="../assets/icons/php.png" alt="PHP">
          <span>PHP (básico)</span>
        </li>
        <li class="tech">
          <img class="tech-icons" src="../assets/icons/mysql.png" alt="MySQL">
          <span>MySQL</span>
        </li>
        <li class="tech">
          <img class="tech-icons" src="../assets/icons/node-js.png" alt="Node.js">
          <span>Node.js</span>
        </li>
        <li class="tech">
          <img class="tech-icons" src="../assets/icons/vue.png" alt="Vue.js">
          <span>Vue.js</span>
        </li>
        <li class="tech">
          <img class="tech-icons" src="../assets/icons/nest-js-icon.png" alt="NestJS">
          <span>NestJS</span>
        </li>
        <li class="tech">
          <img class="tech-icons" src="../assets/icons/Angular.png" alt="Angular">
          <span>Angular</span>
        </li>
        <li class="tech">
          <img class="tech-icons" src="../assets/icons/laravel.png" alt="Laravel">
          <span>Laravel</span>
        </li>
        <li class="tech">
          <img class="tech-icons" src="../assets/icons/Unity.png" alt="Unity (básico)">
          <span>Unity (básico)</span>
        </li>
        <li class="tech">
          <img class="tech-icons" src="../assets/icons/git.png" alt="Git">
          <span>Git</span>
        </li>
        <li class="tech">
          <img class="tech-icons" src="../assets/icons/github.png" alt="GitHub">
          <span>GitHub</span>
        </li>
      </ul>
    </div>
    <div>
      <h2>Habilidades blandas</h2>
      <ul id="softskills">
        <li class="tech">Comunicación efectiva</li>
        <li class="tech">Trabajo en equipo</li>
        <li class="tech">Responsabilidad</li>
        <li class="tech">Orientación al detalle</li>
        <li class="tech">Aprendizaje continuo</li>
        <li class="tech">Creatividad</li>
        <li class="tech">Perseverancia</li>
      </ul>
    </div>
  </section>
  
  <section id="proyectos">
    <div>
      <h2>Mis proyectos</h2>
      <article>
          <h3>Sistema de Control de Dictámenes para equipos electrónicos del H. Ayuntamiento de Coatzacoalcos</h3>
          <p>
          Aplicación web desarrollada para el H. Ayuntamiento de Coatzacoalcos, con el objetivo de gestionar y controlar los dictámenes para 
          el diagnóstico, alta y baja de equipos electrónicos. Permite registrar y controlar el estado de los dictámenes existentes, emitir
          diagnósticos para ser revisado por el área de ingresos, y posteriormente, generará dictámenes por sí mismo.
        </p>
        <small>NestJS + SQLServer + Docker</small>
      </article>
      <article>
          <h3>Sistema de Gestión de Inventarios para almacén de carnes de taquería local</h3>
          <p>
            Aplicación web desarrollada para una empresa local, con el objetivo de gestionar y controlar los inventarios de sus productos 
            cárnicos y derivados. Permite registrar y controlar el estado de los productos existentes, emitir reportes de inventario, 
            y generar alertas para productos con bajo stock.
          </p>
          <small>Laravel + Vue.js + MySQL</small>
      </article>
      <article>
          <h3>SinapTEA</h3>
          <p>
            Aplicación móvil recreativa desarrollada para niños con Trastorno del Espectro Autista (TEA). Incluye actividades interactivas 
            diseñadas para estimular habilidades cognitivas, además de personalización de un avatar para fortalecer la autopercepción y la 
            autoestima de los niños. El proyecto se desarrolló en colaboración con un equipo multidisciplinario, incluyendo psicólogos y 
            terapeutas especializados en TEA, para asegurar que las actividades fueran adecuadas y beneficiosas para los usuarios finales.
          </p>
          <small>Unity + C#</small>
      </article>
      <article>
        <h3>Prototipado DatIA</h3>
        <p>
          Prototipado de alta fidelidad de aplicación móvil orientada a los dueños de MyPymes, con el objetivo de facilitar la conexión con la
          tecnología mediante la difusión en sus redes sociales y un chat de inteligencia artificial para resolver dudas y brindar asesoría 
          personalizada sobre el uso de herramientas digitales para mejorar su negocio.
        </p>
        <small>Figma</small>
      </article>
      <article>
        <h3>Frontend foro Twitterclone</h3>
        <p>
          Aplicación web de tipo foro, inspirada en Twitter, con el objetivo de permitir a los usuarios crear y compartir mensajes, 
          seguir a otros usuarios, y interactuar con el contenido publicado por la comunidad.
        </p>
        <small>Angular</small>
      </article>
      <article>
        <h3>BD IMSS</h3>
        <p>
          Simulación de base de datos para el Instituto Mexicano del Seguro Social (IMSS), con el objetivo de gestionar y controlar la 
          información de los empleados, derechohabientes, consultas médicas, expedientes, farmacia, servicios adicionales, entre otros.
        </p>
        <small>MySQL</small>
      </article>
    </div>
  </section>
  
  <div>
    <h2>Contáctame</h2>
    <p>Correo: jorgeabarriosc199@gmail.com</p>
    <p>LinkedIn: Jorge Arturo Barrios Laureani</p>
    <p>GitHub: BarLau45</p>
  </div>
</template>

<style scoped>
:global(body) {
  background-color: #100d17;
  color: #c9d1d9;
  font-family: 'Fira Code', monospace;
}

header {
  width: 40%;
  padding-left: 14%;
}

#barra-superior {
  background-color: #1e172c;
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: space-between;
  padding: 1rem;
  border-radius: 0%;
}

#navegacion {
    width: 50%;
    text-align: center;
    float: right;
    margin-top: 20px;
    
}

.elemnav {
    flex-grow: 1;
    flex-basis: 200;
    margin-right: 20px;
    width: 100%;
}

#stack, #softskills {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.tech {
  padding: 0.7rem 2rem;
  border-radius: 12px;
}

h1, h2 {
  color: #58ff74;
}

h2 {
  border-bottom: 1px solid #30363d;
  padding-bottom: 5px;
}

div {
  max-width: 70%;
  margin: auto;
}

section {
  padding: 2rem;
  margin: 2rem 0;
  border-radius: 16px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.05);
}

article, li {
  background-color: #1e172c;
  border: 1px solid #eee;
  padding: 1rem;
  border-radius: 12px;
  margin-bottom: 1rem;
  transition: 0.2s;
  list-style-type: none;
}

article:hover, li:hover {
  border-color: #2563eb;
}


a:link, a:visited {
    text-decoration: none; 
    color: #58ff74;
}

.tech-icons {
  width: 20px;
  height: 20px;
  margin-right: 10px;
}

</style>
