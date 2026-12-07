# Pulso MKS — Plataforma SaaS Multi-Tenant de Publicidad IA, Social CRM y Mercado Libre

> **Repositorio público de Showcase Técnico y Arquitectura.**  
> El código fuente productivo permanece privado por propiedad intelectual de **MKS Soluciones Tecnológicas**.  
> 🌐 **Producto en vivo:** [https://soltecmks.com/pulsoMKS](https://soltecmks.com/pulsoMKS) · 🚀 **App SaaS:** [https://soltecmks.com/app/](https://soltecmks.com/app/)

---

## El Problema que Resuelve

Comercios y PyMEs pierden ventas todos los días por falta de tiempo para producir contenido visual, publicar con constancia en redes, responder consultas fuera de horario en Instagram/Facebook y mantener sincronizado su catálogo y preguntas en Mercado Libre.

**Pulso MKS** unifica todo el flujo comercial en una plataforma **SaaS multi-tenant** diseñada para **71 rubros comerciales**, combinando generación multimodal con IA, programación en calendario mensual, Social CRM conversacional con derivación limpia a WhatsApp (`wa.me`) e integración nativa con Mercado Libre.

---

## Arquitectura del Sistema

```mermaid
flowchart LR
    User[Cliente / Navegador SPA] -->|HTTPS + WAF| CF[Cloudflare DNS & WAF]
    CF --> Nginx[Nginx Reverse Proxy]
    Nginx --> Web[Express Web App & API]
    Web --> DB[(SQLite WAL Multi-Tenant)]
    Web --> R2[(Cloudflare R2 - Media)]
    Web --> Redis[(Redis / BullMQ)]
    Redis --> Worker[Worker Asíncrono]
    Worker --> FFmpeg[FFmpeg 1080x1920]
    Worker --> Gemini[Google Gemini API]
    Worker --> Meta[Meta Graph API IG/FB]
    Worker --> ML[Mercado Libre API]
    Worker -->|Backups AES-256-GCM| R2Bkp[(Cloudflare R2 Privado)]
```

### Componentes Clave
- **API & SPA Multi-Tenant (`Express`):** aislamiento estricto de datos por `tenantId` en base de datos y prefijos de almacenamiento (`tenants/<id>/`), shortlinks con tracking `/w/:code` → `https://wa.me/...`, y portal corporativo unificado.
- **Procesamiento Asíncrono (`BullMQ + Redis`):** colas desacopladas para transcodificación de video vertical con **FFmpeg** (`1080×1920`), publicación programada con claim atómico, atención IA en webhooks y mantenimiento/respaldos.
- **Motor IA (`Google Gemini API`):** generación de copies y piezas creativas adaptadas al rubro del cliente, análisis multimodal y asistente conversacional 24/7 con pausa humana automática.
- **Integración Mercado Libre:** flujo OAuth 2.0 PKCE, selector scrolleable de categorías, modelo User Products, subida binaria de imágenes, detección automática de moderaciones y respuestas asistidas por IA.
- **Calendario Mensual Interactivo:** planificación visual de publicaciones por día, formato y estado con reprogramación rápida.

---

## Seguridad y Calidad en Producción

- **Cifrado de secretos y respaldos:** tokens OAuth y backups diarios de SQLite (`VACUUM INTO`) cifrados con **AES-256-GCM** hacia un bucket privado dedicado en Cloudflare R2 (separado del bucket de media y protegido por regla WAF).
- **Hardening web:** CORS por whitelist, validación estricta de `Origin` anti-CSRF, protección anti-SSRF con validación DNS y límite de streaming, prevención de XSS/IDOR, Helmet, rate limiting y cuotas mensuales atómicas en SQLite (`BEGIN IMMEDIATE`).
- **Testing automatizado:** suite de **65 pruebas automatizadas** (`node:test`) cubriendo aislamiento multi-tenant, seguridad, OAuth, webhooks, cuotas y flujos de API.

---

## Stack Tecnológico

`Node.js` · `Express` · `SQLite (WAL)` · `Redis` · `BullMQ` · `Google Gemini API` · `Meta Graph API` · `Mercado Libre API` · `Cloudflare R2 (AWS S3 SDK)` · `FFmpeg` · `Docker` · `Nginx` · `Cloudflare WAF`

---

## Autor y Contacto

Desarrollado por **Oreste Daniel Baudino** — **MKS Soluciones Tecnológicas**  
🌐 [soltecmks.com](https://soltecmks.com) · 💼 [LinkedIn](https://www.linkedin.com/in/soltecmks) · ✉️ `contacto@soltecmks.com`
