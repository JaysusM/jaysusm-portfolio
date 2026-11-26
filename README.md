# Jesús Martín — Personal Portfolio

Personal portfolio for **Jesús Martín**, Lead Full Stack Engineer based in Málaga, Spain. Built with [Astro 7](https://astro.build/) and self-hosted typography (`Bricolage Grotesque`, `Source Sans 3`, and `Chivo Mono`) with zero client-side UI framework overhead.

## Highlights

- **Gallery Editorial UI:** Sunlit porcelain surface palette (`#F6F5F1`) paired with deep botanical pine (`#164A3B`) and bronze accents.
- **Skill Showcase:** Structured engineering capability breakdown covering AI & MCP architecture, polyglot backend systems, frontend craft, and cloud-native AWS / Kubernetes infrastructure.
- **Career Progression:** Nested timeline reflecting progression from Mid → Senior → Lead Full Stack Engineer at Institutional Investment Group (2IG), along with prior roles and education.
- **CV & Direct Contact:** Built-in access to the downloadable PDF CV (`public/MartinRuiz_Jesus_Curriculum.pdf`), email, LinkedIn, and GitHub.
- **Mobile-First Navigation & Layout:** Responsive header drawer, tailored mobile hero framing, and accessible touch targets across phone, tablet, and desktop viewports.
- **Configurable Projects Section:** Projects are hidden by default via `showProjects: false` in [`src/information.json`](src/information.json) and can be toggled on at any time.

## Tech Stack

- [Astro 7](https://astro.build/)
- TypeScript 6 (`astro check`)
- Self-hosted fonts via `@fontsource/bricolage-grotesque`, `@fontsource/source-sans-3`, and `@fontsource/chivo-mono`
- Prettier with `prettier-plugin-astro`

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) `>= 22.23.4`

### Local Development

```sh
git clone https://github.com/JaysusM/jaysusm-portfolio.git
cd jaysusm-portfolio
npm install
npm run dev
```

### Production Build & Type Check

```sh
npm run build
npm run preview
```

## Customization

All portfolio content lives in [`src/information.json`](src/information.json):

- Update bio, principles, skills, experience, education, or social links directly in the JSON.
- Toggle the Projects section by changing `"showProjects": false` to `true`.
- Replace [`public/profile.jpg`](public/profile.jpg) to update the portrait photo.
- Replace [`public/MartinRuiz_Jesus_Curriculum.pdf`](public/MartinRuiz_Jesus_Curriculum.pdf) (or update `cvUrl`) to publish a newer CV.

## Contact

- **Email:** [jmartinruiz26@gmail.com](mailto:jmartinruiz26@gmail.com)
- **LinkedIn:** [linkedin.com/in/jaysusm](https://www.linkedin.com/in/jaysusm/)
- **GitHub:** [github.com/JaysusM](https://github.com/JaysusM)
