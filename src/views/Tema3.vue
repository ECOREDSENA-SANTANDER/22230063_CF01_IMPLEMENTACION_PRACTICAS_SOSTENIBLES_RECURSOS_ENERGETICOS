<template lang="pug">
.curso-main-container.pb-3
  BannerInterno
  .container.tarjeta.tarjeta--blanca.p-4.p-md-5.mb-5
    .titulo-principal.color-acento-contenido
      .titulo-principal__numero
        span 3
      h1 Contexto energético nacional y regulación

    .row.justify-content-center.align-items-center.mb-5(data-aos="fade-right")
      .col-lg-12
        .bloque-texto-g.bloque-texto-g--inverso.color-acento-botones.p-4.p-lg-5.mb-0
          .bloque-texto-g__img(
            :style="{'background-image': `url(${require_src('@/assets/curso/tema3/1.png')})`}"
          )
          .bloque-texto-g__texto.p-lg-5.p-4
            p.mb-0 El contexto geográfico de Colombia, la disponibilidad de recursos naturales y las políticas energéticas históricas han configurado una matriz energética particular, caracterizada por una alta dependencia de fuentes hidráulicas. Esta composición representa desafíos importantes para la resiliencia del sistema, especialmente frente a fenómenos climáticos, pero también ofrece oportunidades para fortalecer la diversificación y la incorporación de energías renovables.

    p.mb-5(data-aos="fade-left") La matriz energética se entiende como la combinación de fuentes primarias utilizadas para generar electricidad en el país. Entre sus componentes se destacan:

    .row.justify-content-center.align-items-stretch.mb-5(data-aos="fade-right")
      .col-lg-4.col-md-6.pe-lg-0.pe-md-0.mb-lg-0.mb-4.mb-md-4
        .bg21.p-lg-5.p-4.h-100
          img.img-t.img-a.mb-4(src='@/assets/curso/tema3/2.svg')
          h3.mb-4.text-center Dominio hidroeléctrico
          p.mb-0 Históricamente, la mayor parte de la capacidad instalada proviene de centrales hidroeléctricas basadas en ríos y embalses. La implicación de este dominio es que el sistema se vuelve vulnerable a fenómenos climáticos como El Niño, que reducen significativamente los caudales y comprometen la resiliencia del suministro eléctrico. Esta situación exige contar con fuentes de respaldo que garanticen la continuidad del servicio.
      .col-lg-4.col-md-6.ps-lg-0.pe-lg-0.ps-md-0.mb-lg-0.mb-4.mb-md-4
        .bg22.p-lg-5.p-4.h-100
          img.img-t.img-a.mb-4(src='@/assets/curso/tema3/3.svg')
          h3.mb-4.text-center Fuentes de respaldo
          p.mb-0 La generación térmica (carbón, gas y combustibles líquidos) se activa en épocas de sequía para cubrir la demanda. Aunque garantiza seguridad energética, incrementa de manera significativa la huella de carbono del sistema.
      .col-lg-4.col-md-6.ps-lg-0.ps-md-0.mb-lg-0.mb-4.mb-md-0
        .bg23.p-lg-5.p-4.h-100
          img.img-t.img-a.mb-4(src='@/assets/curso/tema3/4.svg')
          h3.mb-4.text-center Transición hacia ERNC
          p.mb-0 En la última década se ha promovido de manera sostenida la incorporación de energías renovables no convencionales, principalmente solar fotovoltaica y eólica, con el fin de diversificar la matriz y reducir las emisiones asociadas al sector eléctrico.

    p.mb-5(data-aos="fade-left") Durante el periodo comprendido entre agosto de 2024 y julio de 2025, más de las tres cuartas partes del consumo eléctrico del país provinieron de fuentes bajas en carbono, lo que representa alrededor del 74 % del total. La energía hidroeléctrica continúa siendo la principal fuente, aportando aproximadamente el 65 %. Las fuentes fósiles, por su parte, generaron algo más de una cuarta parte de la electricidad, con contribuciones cercanas al 14 % por parte del gas y al 8 % por parte del carbón. Aunque aún es minoritaria, la energía solar alcanzó un aporte cercano al 5 %. El consumo de petróleo y biocombustibles aparece en proporciones marginales.

    .bg20.p-4.mb-5(data-aos="fade-right")
      .row.justify-content-center.align-items-center.mb-0
        .col-lg-3.mb-lg-0.mb-4
          img.img-t.img-a(src='@/assets/curso/tema3/5.svg')
        .col-lg-9
          p.mb-0 En cuanto al consumo eléctrico per cápita, en 2025 se registró una disminución frente al récord histórico del año anterior. El valor alcanzó 1662 kWh por persona, lo que equivale a una reducción de 43 kWh respecto a 2024. La generación per cápita de electricidad proveniente de fuentes bajas en carbono también mostró una caída: en 2025 se produjo un total de 1226 kWh por persona, es decir, 81 kWh menos que el máximo alcanzado en 2017. Estas reducciones resultan preocupantes en un contexto global que exige aumentos sostenidos en la generación limpia para apoyar un futuro energético más electrificado y sostenible.

    .row.justify-content-center.align-items-center.mb-5(data-aos="fade-left")
      .col-lg-12
        .bg4.p-4.mb-2
          .titulo-sexto.mb-4
            h5 Figura 12. 
            | Composición matriz energética colombiana para el año 2024
          .row.justify-content-center.align-items-center.mb-0
            .col-lg-8
              img.mb-0(src='@/assets/curso/tema3/6.svg' alt='Gráfico circular que muestra la composición de la matriz eléctrica de Colombia, donde el 64 % corresponde a fuentes bajas en carbono, principalmente hidroeléctrica con un 58.1 %, seguida de gas, carbón, solar, biocombustibles y petróleo.')
        figcaption Nota. Adaptado de Matriz Energética de Colombia, de Low Carbon Power, 2024, LowCarbonPower.org.

    .tit.mb-5
      img(:src="require_src('@/assets/curso/tema1/sub.svg')")
      h3.mb-0 Retos estratégicos

    .row.justify-content-center.align-items-center.mb-4(data-aos="fade-right")
      .col-lg-9
        p.mb-4 La transformación de la matriz de generación eléctrica en Colombia plantea retos estratégicos que requieren acciones orientadas a fortalecer la seguridad energética, diversificar las fuentes de generación y garantizar la sostenibilidad ambiental. Entre los principales desafíos se destacan: 
        ul.lista-ul.mb-0
          li.d-flex.mb-2
            i.fas.fa-angle-right
            p.mb-0 #[b Seguridad del suministro:] garantizar la atención continua de la demanda eléctrica, especialmente durante periodos de escasez hídrica y variabilidad climática, mediante el fortalecimiento de la capacidad de generación y la disponibilidad de fuentes complementarias. 
          li.d-flex.mb-2
            i.fas.fa-angle-right
            p.mb-0 #[b Integración de energías renovables no convencionales (ERNC):] fortalecer la infraestructura de transmisión y distribución, así como las condiciones técnicas necesarias para incorporar nuevos proyectos solares y eólicos al Sistema Interconectado Nacional (SIN).
          li.d-flex.mb-2
            i.fas.fa-angle-right
            p.mb-0 #[b Diversificación de la matriz de generación:] promover la incorporación de diferentes tecnologías y fuentes energéticas que permitan reducir la dependencia de la generación hidroeléctrica y mejorar la capacidad de respuesta ante cambios en las condiciones climáticas.
          li.d-flex.mb-0
            i.fas.fa-angle-right
            p.mb-0 #[b Gestión ambiental:]  prevenir, controlar y mitigar los impactos ambientales asociados con la construcción, operación y mantenimiento de los proyectos de generación, así como con la extracción y el transporte de combustibles utilizados en las plantas térmicas.
      .col-lg-3.d-none.d-lg-block
        img(src='@/assets/curso/tema3/7.png')

    .bg24.p-4.mb-5 
      p.mb-0 Durante el tercer trimestre de 2026 ingresaron cuarenta y dos (42) proyectos de generación de energía eléctrica, con una capacidad total de 698,2 MW, distribuidos en diferentes departamentos del territorio nacional. Estas iniciativas contribuyen al fortalecimiento de la capacidad de generación del país y a la diversificación de la matriz energética, mediante la incorporación de proyectos de generación distribuida y otras alternativas de aprovechamiento de fuentes renovables. 

    p.mb-5(data-aos="fade-right") La distribución geográfica de estos proyectos evidencia una importante participación de departamentos como Cundinamarca, Atlántico, Cesar y Tolima, entre otros, lo que refleja el desarrollo de nuevas iniciativas energéticas en diferentes regiones de Colombia. Su incorporación representa un avance en el fortalecimiento del Sistema Interconectado Nacional (SIN) y plantea la necesidad de continuar desarrollando estrategias de planificación, infraestructura y gestión ambiental que permitan garantizar una transición energética sostenible, segura y confiable. 

    .row.justify-content-center.align-items-center.mb-5(data-aos="fade-left")
      .col-lg-12
        .bg4.p-4.mb-2
          .titulo-sexto.mb-4
            h5 Figura 13. 
            | Proyectos de generación de energía para el año 2024
          .row.justify-content-center.align-items-center.mb-0
            .col-lg-9
              img.mb-0(src='@/assets/curso/tema3/8.png' alt='Mapa de Colombia que muestra, por departamentos, la ubicación y capacidad en megavatios de diferentes proyectos de generación energética instalados en 2024.')
        figcaption Nota. Adaptado de Proyectos de generación primer semestre del 2024, de Andesco, 2024.

    .row.justify-content-center.align-items-center.mb-0(data-aos="fade-right")
      .col-lg-6
        p.mb-4 Durante el tercer trimestre de 2026 ingresaron cuarenta y dos (42) proyectos de generación de energía eléctrica, con una capacidad total de 698,2 MW. Estos proyectos se encuentran distribuidos en diferentes departamentos de Colombia y corresponden a iniciativas de generación que contribuyen al fortalecimiento de la capacidad energética del país. 
        p.mb-4 Entre los departamentos con proyectos registrados se destacan Cundinamarca, con 309,9 MW; Atlántico, con 184,99 MW; Cesar, con 80 MW; Tolima, con 48,8 MW; Norte de Santander, con 19,9 MW; Antioquia, con 13,86 MW; Magdalena, con 11,88 MW, y Caldas, con 9,2 MW, entre otros. Asimismo, se identifican proyectos de generación distribuida y otras iniciativas de generación solar, cuyos nombres y capacidades se presentan en el mapa.  
        .row.justify-content-center.align-items-stretch.mb-0
          .col-lg-6
            img.h-100(src='@/assets/curso/tema3/11.png')
          .col-lg-6
            .bg25.p-4.mb-lg-0.mb-5.cen.h-100
              p.mb-0 La incorporación de estos proyectos representa un aporte al desarrollo de la matriz energética nacional, al ampliar la capacidad de generación eléctrica y fortalecer la participación de nuevas iniciativas en el Sistema Interconectado Nacional (SIN). 
      .col-lg-6
        .titulo-sexto.mb-lg-5.mb-4
          h5 Figura 14. 
          | Capacidad de los proyectos de generación por departamento
        img.mb-2(src='@/assets/curso/tema3/9.svg' alt='Tabla que muestra la capacidad efectiva neta en megavatios de tres tecnologías de generación eléctrica en Colombia: hidráulica (13.220 MW, 63,7 %), térmica (6.274 MW, 30,2 %) y solar (1.273 MW, 6,1 %).')
        figcaption Nota. Adaptado de Proyectos de generación del tercer trimestre de 2026, de XM, 2026.


    separador
    #t_3_1.titulo-segundo.mb-5
      h2 3.1 Regulación y sostenibilidad

    p.mb-5(data-aos="fade-left") El marco normativo en Colombia no solo permite la transición energética, sino que la impulsa mediante incentivos y obligaciones, lo cual es fundamental para la planificación de la gestión ambiental.

    .tit.mb-5(data-aos="fade-right")
      img(:src="require_src('@/assets/curso/tema1/sub.svg')")
      h3.mb-0 Leyes Fundamentales para la gestión sostenible

    .row.justify-content-center.align-items-center.mb-0(data-aos="fade-left")
      .col-lg-10
        .row.justify-content-center.align-items-stretch.mb-lg-5.mb-4
          .col-lg-6.mb-4.mb-xl-0
            .tarjeta-numerada.color-primario.p-4.h-100.mb-0
              .tarjeta-numerada__numero
                .h2 1
              p.text-center.mx-3.mb-4 
                b Ley 697 de 2001 (Uso Racional y Eficiente de la Energía - URE)
              ul.lista-ul.mx-3.mb-0
                li.d-flex.mb-4
                  i.fas.fa-star
                  p.mb-0 Fue la primera ley que estableció la obligatoriedad de fomentar el Uso Racional y Eficiente de la Energía (URE).
                li.d-flex.mb-0
                  i.fas.fa-star
                  p.mb-0 Puso las bases para las auditorías energéticas y la implementación de programas de ahorro, enfocándose en la eficiencia como política de Estado.
          .col-lg-6.mb-4.mb-xl-0
            .tarjeta-numerada.color-secundario.p-4.h-100.mb-0
              .tarjeta-numerada__numero
                .h2 2
              p.text-center.mx-3.mb-lg-5.mb-4  
                b Ley 2099 de 2021 (transición energética)
              ul.lista-ul.mx-3.mb-0
                li.d-flex.mb-4
                  i.fas.fa-star
                  p.mb-0 Es la normativa más reciente y estratégica. Fortalece los instrumentos de la URE y la integración de las ERNC.
                li.d-flex.mb-4
                  i.fas.fa-star
                  p.mb-0 #[b Incentivos clave:] establece beneficios tributarios (ejemplo: deducción de renta, exención de IVA y arancel) para proyectos e inversiones en eficiencia energética y autogeneración con fuentes renovables.
                li.d-flex.mb-0
                  i.fas.fa-star
                  p.mb-0 #[b Implicación:] permite al gestor justificar la viabilidad económica de los proyectos de sostenibilidad al incorporar los ahorros fiscales como parte del análisis de VAN/TIR.
      
    .row.justify-content-center.align-items-center.mb-5(data-aos="fade-right")
      .col-lg-12
        img(src='@/assets/curso/tema3/10.png')

    .row.justify-content-center.align-items-center.mb-5(data-aos="fade-left")
      .col-lg-12
        .titulo-sexto
          h5 Tabla 2. 
          | Marco normativo fundamental
        .tabla-a.tab2
          table
            thead
              tr
                th Principio de sostenibilidad
                th Regulación Colombiana
                th Resultado de la aplicación
            tbody
              tr
                td Eficiencia
                td Ley 697 (URE), Ley 2099 (incentivos).
                td Reducción de Ci (generación) en la factura y mejora del rendimiento operativo.
              tr
                td Renovabilidad
                td Ley 2099 (autogeneración), CREG (Regulación de Conexión).
                td Diversificación de la matriz y cumplimiento de metas de descarbonización.
              tr
                td Circularidad
                td Normativa ambiental sobre gestión de residuos peligrosos (aplicable a baterías y residuos electrónicos).
                td Minimización del impacto en la fase de fin de ciclo de equipos de ERNC.

    p.mb-0(data-aos="fade-right") El conocimiento de estas leyes permite al aprendiz consultar la normativa vigente y relacionar los principios de sostenibilidad con los requerimientos legales, asegurando que las futuras estrategias de eficiencia y mitigación no solo sean viables, sino también legales y fiscalmente atractivas.


</template>

<script>
export default {
  name: 'Tema3',
  data: () => ({
    // variables de vue
  }),
}
</script>

<style lang="sass"></style>
