# MDLFP

Equipo de desarrollo de software formado por 5 integrantes, trabajando bajo metodología **Scrum**.

Actualmente enfocados en el desarrollo de **AgendaGo**, una plataforma SaaS multi-tenant de agendamiento de citas.

---

## 🧭 Sobre el equipo

- **Metodología:** Scrum (sprints, daily standups, retrospectivas)
- **Scrum Master:** Edgardo Valle
- **Arquitectura de trabajo:** Frontend y backend separados
- **Comunicación:** Español

---

## 🚀 Proyecto actual: AgendaGo

Plataforma SaaS de agendamiento multi-tenant con las siguientes características principales:

- Multi-tenancy basado en subdominios
- Recordatorios vía WhatsApp Business API
- Autenticación con flujos diferenciados (dueño de negocio / cliente final)

### Stack tecnológico

| Área | Tecnología |
|---|---|
| Frontend | Next.js, TypeScript, Tailwind CSS v4 |
| Backend | Prisma, Supabase |
| Validación de formularios | Zod + React Hook Form |
| Mocking API | MSW |
| Arquitectura | MVC por capas |

---

## 👥 Roles

| Rol | Responsabilidad |
|---|---|
| Scrum Master / Frontend | Edgardo Valle |
| Backend | Por definir en el equipo |
| ... | ... |

> Completa esta tabla con los nombres y roles de cada integrante del equipo.

---

## 📁 Estructura del repositorio

```
mdlfp/
├── frontend/          # Aplicación Next.js
├── backend/           # API con Prisma + Supabase
├── docs/              # Documentación (Vision Document, diagramas, etc.)
└── README.md
```

> Ajusta esta estructura según cómo estén organizados sus repositorios (mono-repo o repos separados).

---

## 🛠️ Cómo levantar el proyecto

### Requisitos previos

- Node.js (versión recomendada por el proyecto)
- pnpm / npm / yarn
- Cuenta y credenciales de Supabase

### Instalación

```bash
git clone <url-del-repositorio>
cd mdlfp
npm install
```

### Variables de entorno

Copia el archivo de ejemplo y completa tus credenciales:

```bash
cp .env.example .env.local
```

### Ejecutar en desarrollo

```bash
npm run dev
```

---

## 🗂️ Flujo de trabajo (Scrum)

- **Sprints:** duración definida por el equipo
- **Daily standup:** avances, bloqueos y próximos pasos
- **Backlog:** gestionado en [herramienta de gestión, ej. Jira/Trello/Notion]
- **Definition of Done:** código revisado, probado y desplegado a entorno de staging

---

## 🤝 Cómo contribuir

1. Crea una rama a partir de `main` o `develop`: `feature/nombre-de-la-feature`
2. Realiza tus cambios con commits descriptivos
3. Abre un Pull Request describiendo el cambio
4. Espera revisión de al menos un integrante del equipo antes de mergear

---

## 📄 Licencia

Proyecto privado — uso interno del equipo MDLFP.
