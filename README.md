<!--
  Ahmad Raza — GitHub Profile README (premium developer edition, 24 Dec 2026)
  Style reference: github.com/abhisheknaiidu/awesome-github-profile-readme
  (Dynamic Realtime + Typing Mode + Badges + Icons)
  Goes in repo: ahmadraza-developer/ahmadraza-developer  →  README.md
-->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=220&section=header&text=Ahmad%20Raza&fontSize=54&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Software%20Developer%20%7C%20Web%20Developer&descAlignY=58&descSize=20" alt="Ahmad Raza — Software Developer" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ahmadraza-developer">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=38BDF8&center=true&vCenter=true&width=720&lines=I+build+web+applications+%26+e-commerce+platforms;PHP+%7C+JavaScript+%7C+MySQL+%7C+WordPress;Clean+code.+Fast+performance.+Real+products." alt="I build web applications and e-commerce platforms" />
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=ahmadraza-developer&label=Profile%20views&color=0e75b6&style=for-the-badge" alt="Profile views" />
  <a href="https://github.com/ahmadraza-developer?tab=followers"><img src="https://img.shields.io/github/followers/ahmadraza-developer?label=Followers&style=for-the-badge&color=2C5364" alt="GitHub followers" /></a>
  <img src="https://img.shields.io/badge/Open%20to-Freelance%20Projects-22c55e?style=for-the-badge" alt="Open to freelance projects" />
</p>

<p align="center">
  <a href="https://ahmad-raza-official.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Website-0F2027?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio website" /></a>
  <a href="https://www.truelancer.com/freelancer/ahmadraza3135"><img src="https://img.shields.io/badge/Hire%20Me-Truelancer-1e88e5?style=for-the-badge&logo=freelancer&logoColor=white" alt="Hire me on Truelancer" /></a>
</p>

---

## 👨‍💻 About Me

I'm **Ahmad Raza**, a software developer from **Pakistan** with **2 years of hands-on experience** building web applications, e-commerce platforms and content portals that real people use every day.

```javascript
const ahmad = {
  role: "Software Developer",
  location: "Pakistan",
  stack: ["PHP", "JavaScript", "HTML5", "CSS3", "MySQL", "WordPress", "WooCommerce"],
  focus: ["Web Applications", "E-commerce", "Custom Plugins", "Performance"],
  currentlyBuilding: "Open-source tools for web developers",
  openTo: "Freelance projects & collaboration"
};
```

- 🔭 Building web applications and e-commerce platforms
- 🧩 Developing custom plugins, snippets and developer tools
- ⚡ Obsessed with clean code, fast load times and smooth UX
- 🌱 Growing in open source — one useful repository at a time
- 💬 Ask me about **PHP, JavaScript, WordPress development, WooCommerce, MySQL**
- 📫 Reach me through my **[portfolio](https://ahmad-raza-official.vercel.app/)** or **[Truelancer](https://www.truelancer.com/freelancer/ahmadraza3135)**

---

## 🛠️ Languages & Tools

<p align="center">
  <img src="https://skillicons.dev/icons?i=php,js,html,css,mysql,wordpress,git,github,vscode" alt="PHP, JavaScript, HTML, CSS, MySQL, WordPress, Git, GitHub, VS Code" />
</p>

**Languages**
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**Frameworks & Platforms**
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=flat-square&logo=wordpress&logoColor=white)
![WooCommerce](https://img.shields.io/badge/WooCommerce-96588A?style=flat-square&logo=woocommerce&logoColor=white)
![Elementor](https://img.shields.io/badge/Elementor-92003B?style=flat-square&logo=elementor&logoColor=white)

**Tools**
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)

---

## 🚀 Featured Projects

| Project | What it is | Stack | Live |
|---|---|---|---|
| **FilmyBit** | Movie / entertainment content portal | WordPress · PHP · MySQL | [filmybit.com](https://filmybit.com) |
| **GlowKaro** | Skincare & cosmetics e-commerce platform | WooCommerce · PHP · JavaScript | [glowkaro.com](https://glowkaro.com) |
| **AyahNest** | Online learning platform — 1-on-1 courses for global students | WordPress · PHP · CSS | [ayahnest.com](https://ayahnest.com) |

---

## 💻 Code I Write

A real snippet from my e-commerce work — hide prices for logged-out visitors and show a login prompt instead:

```php
add_filter( 'woocommerce_get_price_html', 'ar360_hide_price_logged_out', 10, 2 );

function ar360_hide_price_logged_out( $price, $product ) {
    if ( ! is_user_logged_in() ) {
        return '<a href="' . esc_url( wp_login_url( get_permalink( $product->get_id() ) ) ) . '">Login to see price</a>';
    }
    return $price;
}
```

---

## 🏆 Certification

**WordPress Development — DigiSkills.pk** (Ignite & Virtual University)
DSTP 3.0, Batch-03 · Issued July 2026 · Cert ID: `PYCV466MK` · [Verify](https://digiskills.pk/verify/)

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=ahmadraza-developer&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="Ahmad Raza GitHub stats" height="165" />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=ahmadraza-developer&theme=tokyonight&hide_border=true" alt="GitHub contribution streak" height="165" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ahmadraza-developer&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ahmadraza-developer/ahmadraza-developer/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ahmadraza-developer/ahmadraza-developer/output/github-contribution-grid-snake.svg" />
    <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/ahmadraza-developer/ahmadraza-developer/output/github-contribution-grid-snake.svg" />
  </picture>
</p>

---

## 🤝 Let's Build Something

Have a web application, e-commerce platform or custom plugin in mind?

**Portfolio:** [ahmad-raza-official.vercel.app](https://ahmad-raza-official.vercel.app/) · **Hire me:** [Truelancer — Ahmad Raza](https://www.truelancer.com/freelancer/ahmadraza3135)

> Clean code, fast performance, delivered on time.

<p align="center">
  <b>Thanks for visiting! ❤️</b><br/>
  If my work helps you, a ⭐ on a repository means a lot.
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=110&section=footer" alt="" width="100%" />
</p>
