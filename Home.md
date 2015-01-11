# FEMRIS

<img src="https://github.com/escudero89/femris/blob/master/core/qml/resources/images/femris_logo.png"
 alt="Femris logo" title="Femris" align="right" />

**__Finite Element Method leaRnIng Software__**

**FEMRIS** es un programa educativo diseñado para el aprendizaje del [Método de Elementos Finitos] [FEM]. Trabaja en conjunto con [MATLAB] o [GNU Octave], brindando de una buena compatibilidad con el software [GiD].

La documentación para éste software, dada su naturaleza educativa, se encuentra dividida en dos partes: una guía de usuario para el [_alumno_] [userGuide], y otra para el [_profesor_] [teacherGuide].

## Instalación Rápida

En proceso de escritura

```bash
 host$ git clone https://github.com/snowplow/snowplow.git
 host$ cd snowplow
 host$ vagrant up && vagrant ssh
guest$ cd /vagrant/3-enrich/scala-common-enrich
guest$ sbt test
```

## Más Información

| **[Documentación Técnica] [techdocs]**     | **[Guía del _Alumno_] [userGuide]**     | **[Guía del _Profesor_] [teacherGuide]**     | **[Roadmap] [roadmap]**           |
|-------------------------------------|-------------------------------|-----------------------------------|---------------------------------------------|
| [![i1] [techdocs-image]] [techdocs] | [![i2] [setup-image]] [setup] | [![i3] [roadmap-image]] [roadmap] | [![i4] [contributing-image]] [contributing] |
| Introducing Snowplow - why we built it and what it does | About the open-source project, our community and how to contribute | A step-by-step guide to running Snowplow | Detailed technical documentation on Snowplow and its five sub-systems |

## Contributing

We're committed to a loosely-coupled architecture for Snowplow and would love to get your contributions within each of the five sub-systems.

If you would like help implementing a new tracker, adding an additional enrichment or loading Snowplow events into an alternative database, check out our **[Contributing] [contributing]** page on the wiki!

## Questions or need help?

Check out the **[Talk to us] [talk-to-us]** page on our wiki.


## Licencia

FEMRIS se encuentra liberado bajo una licencia **LGPL 2.1**:

> FEMRIS is free software; you can redistribute it
> and/or modify it under the terms of the GNU Lesser General
> Public License (LGPL) as published by the Free Software
> Foundation; either version 2.1 of the License, or (at your
> option) any later version.
>
> FEMRIS is distributed in the hope that it will be
> useful, but WITHOUT ANY WARRANTY; without even the implied
> warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR
> PURPOSE. See the GNU Library General Public License for
> more details.
>
> License File at http://www.gnu.org/licenses/lgpl.txt

[FEM]:http://es.wikipedia.org/wiki/M%C3%A9todo_de_los_elementos_finitos
[MATLAB]:http://www.mathworks.com/products/matlab/
[GNU Octave]:https://www.gnu.org/software/octave/
[GiD]:http://www.gidhome.com/

[techdocs]: https://github.com/snowplow/snowplow/wiki/SnowPlow-technical-documentation
[setup]: https://github.com/snowplow/snowplow/wiki/Setting-up-SnowPlow
[roadmap]: https://github.com/snowplow/snowplow/wiki/Product-roadmap
[contributing]: https://github.com/snowplow/snowplow/wiki/Contributing
[userGuide]: https://github.com/snowplow/snowplow/wiki/Contributing
[teacherGuide]: https://github.com/snowplow/snowplow/wiki/Contributing

[techdocs-image]: https://d3i6fms1cm1j0i.cloudfront.net/github/images/techdocs.png
[setup-image]: https://d3i6fms1cm1j0i.cloudfront.net/github/images/setup.png
[roadmap-image]: https://d3i6fms1cm1j0i.cloudfront.net/github/images/roadmap.png
[contributing-image]: https://d3i6fms1cm1j0i.cloudfront.net/github/images/contributing.png

[talk-to-us]: https://github.com/snowplow/snowplow/wiki/Talk-to-us
[license]: http://www.apache.org/licenses/LICENSE-2.0

[website]: http://snowplowanalytics.com
[wiki]: https://github.com/snowplow/snowplow/wiki
[architecture-image]: https://d3i6fms1cm1j0i.cloudfront.net/github-wiki/images/technical-architecture.png
[architecture-doc]: https://github.com/snowplow/snowplow/wiki/Technical-architecture

[setup]: https://github.com/snowplow/snowplow/wiki/Setting-up-SnowPlow
[tech-docs]: https://github.com/snowplow/snowplow/wiki/SnowPlow%20technical%20documentation
[tracker-protocol]: https://github.com/snowplow/snowplow/wiki/snowplow-tracker-protocol
[collector-logs]: https://github.com/snowplow/snowplow/wiki/Collector-logging-formats
[data-structure]: https://github.com/snowplow/snowplow/wiki/canonical-event-model
[looker]: http://www.looker.com/
