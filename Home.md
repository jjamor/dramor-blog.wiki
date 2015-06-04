# Resumen de proyecto

* [Plugin de importacion desde Wordpress](http://import.jekyllrb.com/docs/wordpress/)
* [Importación desde Wordpress y comentarios sobre Disqus](http://blog.8thcolor.com/en/2014/05/migrate-from-wordpress/)
* [Importación desde Blogger](http://import.jekyllrb.com/docs/blogger/)
* [Tema Feeling-Responsive](http://phlow.github.io/feeling-responsive/)

# Temas por hacer en Blog

## Contenido

* (OK) Importar blog de Blogger y Wordpress (se debe repetir, ver más adelante)
* (OK) Cambio de permalinks de wordpress a YYYY/MM/titulo
* (OK) Antes de importar comentarios a Disqus es necesario publicar el blog Wordpress a blog.dramor.net y exportar los datos desde ahí.
* (OK) Importar comentarios en Disqus
* (OK) Mover imágenes a carpeta de imágenes de artículos y cambiar URLs
  ( sustituir: http://dramor.net/archivos/blog por http://blog.dramor.net/images/articles ) (Como esto requiere editar los posts en jekyll, hay que dejarlo bien antes de continuar los siguientes pasos...)
En _posts/* hacemos algo como: `sed -i -e 's/http:\/\/dramor\.net\/archivos\/blog/{{ site\.urlimg }}\/articles/g'`
* (OK) Poner teaser en los últimos artículos (es también información para SEO)
* (PENDIENTE) Hecho todo esto se puede alojar blog.dramor.net en github ([si se pueden usar CNAMES DNS](https://help.github.com/articles/tips-for-configuring-a-cname-record-with-your-dns-provider/))
* (PENDIENTE). Pull request 1: Soporte de tawk.to. Pull request 2: Corrección de la visualización en Android (duplicado enlace a Blog en el menú)

Sobre alojamiento en Github: [1](https://help.github.com/articles/setting-up-a-custom-domain-with-github-pages/) [2](https://help.github.com/articles/about-custom-domains-for-github-pages-sites/) [3](http://stackoverflow.com/questions/9082499/custom-domain-for-github-project-pages) [4](http://www.sarahjikim.com/blog/20140424.html)

## Páginas

* (OK) Revisar /info/ (acerca de)
* (OK) Formulario de contacto, buscar alternativas. (tawk.to)
* (OK) Sidebar: decidir si lo ponemos en el archivo y/o los artículos. por ahora solo listado.

# Otros temas en dramor.net

## Limpieza de http://dramor.net/

* Crear archive.dramor.net en Dreamhost (OK)
* Objetivo quedarnos con lo que hay en github. Para archivar: fichero gece2.0.zip, carpetas nena, kasimoin+kasimoindata, dokuwiki-opensolaris, o publicar en otra URL con PHP (ej: http://archive.dramor.net/ ) (PENDIENTE)
* Otros sitios a archivar: caparty.geek.org.es (alojado en Github) (OK)
* Resto borrar de cuenta en schumann.dreamhost.com.

## Alojamiento de http://dramor.net/ en github

* PARA RESOLVER: Página 404 personalizada, redirecciones de /blog/*
* Renombrar rama master a gh-pages en local y en remoto (ABORT) [Notas Gestión Ramas](http://stackoverflow.com/questions/8762601/how-do-i-rename-my-git-master-branch-to-release)
* Fichero CNAME con contenido www.dramor.net (ABORT)
* Entradas DNS en joker: www.dramor.net alias de jjamor.github.io (OK) y dramor.net un URL-forward a http://www.dramor.net/ (ABORT)

## http://fotos.dramor.net/

* (OK) Posible [plugin para exportar a Flickr](http://gallery2flickr.sourceforge.net/) DESCARTADO: No compatible con Yahoo-Flickr. Importamos todo a mano
* (OK) Convertir fotos.dramor.net en redirección hacia https://www.flickr.com/photos/dramor/albums
* (OK) Crear bloque en blog.dramor.net con la descripción del álbum y enlace a Flickr.

## http://Home.dramor.net/

* (PENDIENTE) Migraremos contenido a blog.dramor.net. Detalle a continuación.
* (REVISAR) Redirecciones 301 a realizar (ref: http://home.dramor.net/ )
  / ==> http://blog.dramor.net/investigacion_cv/<br/>
  cv.html ==> http://blog.dramor.net/investigacion_cv/cv/<br/>
  /pfc/ ==> http://blog.dramor.net/investigacion_cv/pfc/<br/>
  /curriculum/cictcv.pdf ==> http://blog.dramor.net/investigacion_cv/curriculum/cictcv.pdf (forbidden: no requerido)<br/>
  /research.html ==> http://blog.dramor.net/investigacion_cv/investigacion/<br/>
  /research ==> http://blog.dramor.net/investigacion_cv/research/ (copiar árbol)<br/>
  /swlibre.html ==> http://blog.dramor.net/investigacion_cv/swlibre/<br/>

  
  