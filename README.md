# Políticas de MasterTutoriales

Archivo público y firmado de todas las versiones de las políticas de [MasterTutoriales](https://mastertutoriales.com): cada versión publicada se guarda aquí tal como apareció en el sitio, para que cualquiera pueda comprobar qué decía cada documento en cada momento.

El texto vigente siempre es el del sitio. Los avisos de cambios están en el [Centro de Seguridad y Confianza](https://mastertutoriales.com/centro-de-confianza/#actualizacion-de-politicas). Como copia adicional, también hay instantáneas en [Internet Archive](https://web.archive.org/).

## Documentos

| Documento | Versión vigente | En vigor desde | Archivo |
|---|---|---|---|
| Política y Aviso de Privacidad | 2.0 | 16/11/2026 | [politica-de-privacidad/v2.0.md](politica-de-privacidad/v2.0.md) |
| Términos y Condiciones | 2.0 | 16/11/2026 | [terminos-y-condiciones/v2.0.md](terminos-y-condiciones/v2.0.md) |
| Política de Seguridad | 1.0 | 16/11/2026 | [politica-de-seguridad/v1.0.md](politica-de-seguridad/v1.0.md) |
| Derechos de Autor y Descargo de Responsabilidad | 1.0 | 16/11/2026 | [derechos-de-autor/v1.0.md](derechos-de-autor/v1.0.md) |
| Política Editorial | 1.0 | 16/11/2026 | [politica-editorial/v1.0.md](politica-editorial/v1.0.md) |
| Normas de Comentarios | 1.0 | 16/11/2026 | [normas-de-comentarios/v1.0.md](normas-de-comentarios/v1.0.md) |

Las versiones anteriores al 16 de noviembre de 2026 (Privacidad y Términos 1.x, en vigor del 16/11/2025 al 15/11/2026) solo están en Internet Archive.

Cada archivo empieza con un comentario que indica el documento, la versión, la fecha de entrada en vigor y la dirección original. Solo se ha ajustado el formato (títulos y saltos de línea); el texto es el publicado.

## Cómo se actualiza

Cuando una política cambia, se añade un archivo nuevo en su carpeta (por ejemplo, `politica-de-privacidad/v2.1.md`) el día en que se publica el aviso, y esta tabla se actualiza el día en que entra en vigor. Los archivos de versiones anteriores no se modifican nunca.

## Verificar las copias

El archivo `SHA256SUMS` contiene la suma SHA-256 de cada documento y `SHA256SUMS.asc` es su firma con la clave PGP **MasterTutoriales Releases**:

- Huella: `1CDD 5512 3BB2 AF6F DF5D  EF40 984A FB5D 5915 8993`
- Clave pública: [`KEYS.asc`](KEYS.asc) (la misma que firma las versiones de los plugins de MasterTutoriales).

```sh
gpg --import KEYS.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c SHA256SUMS
```

## Contacto

Para cualquier duda sobre estos documentos, escríbenos desde la [página Contacto](https://mastertutoriales.com/contacto/). Si encuentras un problema de seguridad, sigue nuestro [security.txt](https://mastertutoriales.com/.well-known/security.txt).

## Licencia

Textos bajo [CC BY-NC-ND 4.0](LICENSE.md).

---

[mastertutoriales.com](https://mastertutoriales.com) · Santo Domingo, República Dominicana
