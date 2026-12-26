[English](README.md) &nbsp; / &nbsp; **Español**

<h1 align="center">IPsec por políticas con IKEv2</h1>

<p align="center"><a href="https://youtu.be/ueamM29DIdg">Ver el laboratorio</a> &nbsp; · &nbsp; <a href="docs/Documentacion%20Tecnica%20Profesional.pdf">Informe técnico</a> &nbsp; · &nbsp; <a href="./configs/">Archivos de configuración</a></p>

Observa la relación entre el selector de tráfico, el mapa criptográfico y la sesión IKEv2. Dos capturas de IPsec permiten comparar los contadores durante una prueba del cliente.

![Topología original · IPsec por políticas con IKEv2](images/01_topologia.png)

## Cómo leer las evidencias

| Orden | Captura | Origen |
|---|---|---|
| 1 | [Sesión IKEv2](images/02_r1_show_crypto_ikev2_sa.png) | Imagen 02 |
| 2 | [ACL de selección](images/06_r1_show_access_lists_acl_ikev2_policy.png) | Imagen 06 |
| 3 | [Mapa criptográfico](images/07_r1_show_crypto_map.png) | Imagen 07 |
| 4 | [Primera captura](images/03_r1_show_crypto_ipsec_sa_1.png) | Imagen 03 |
| 5 | [Segunda captura](images/04_r1_show_crypto_ipsec_sa_2.png) | Imagen 04 |
| 6 | [Conectividad del cliente](images/08_pc_a_ping_pc_b.png) | Imagen 08 |

Compara los selectores de ambos extremos en sentido inverso. Revisa encapsulación y desencapsulación antes de dar por válido el tráfico bidireccional.

[Todas las capturas](./images/) · [Hoja de comprobación](docs/check.es.md)

Las capturas proceden del laboratorio original. Repite las pruebas únicamente en una red aislada con tus propias direcciones y credenciales.

---

[MIT](LICENSE) · [Traducción](docs/LICENSE.es.md) para las aportaciones originales de Michael Robles. Las dependencias, marcas y obras de terceros conservan sus propias condiciones.

[Consultar el documento original](README.md#original)
