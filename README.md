# seo-audit — Claude Skill

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for auditing and fixing website SEO — technical, on-page and local — with a focus on **Next.js sites targeting Uzbekistan** in Uzbek (Latin & Cyrillic), Russian and English.

**O'zbekcha:** Saytlarni SEO bo'yicha tekshirib, muammolarni muhimlik darajasi bo'yicha tartiblaydigan va mijozga beriladigan hisobot tayyorlaydigan yoki kodni (Next.js) o'zi tuzatadigan Claude skill.

## What it does

1. **Technical SEO** — indexability, robots.txt, sitemap, canonicals, hreflang (`uz`, `uz-Cyrl`, `ru`, `en`), server-side rendering, Core Web Vitals, JSON-LD.
2. **On-page SEO** — titles, meta descriptions, headings, images, internal links, Open Graph.
3. **Keywords** — in Uzbek Latin, Uzbek Cyrillic and Russian (how people in Uzbekistan actually search).
4. **Local SEO** — Google Business Profile, Yandex Business, NAP consistency.
5. **Fixes in code** — Next.js App Router patterns (`generateMetadata`, `app/sitemap.ts`, `app/robots.ts`, JSON-LD).
6. **Report** — score, issues table by severity, quick wins, roadmap, metrics.

It never invents search volumes, never promises rankings and avoids black-hat tactics.

## Install

**Claude app (claude.ai / desktop):** download this repo as ZIP, keep the `seo-audit/` folder at the top level, then go to *Customize → Skills → Upload a skill*.

**Claude Code — all projects:**
```bash
git clone https://github.com/davlatfarruxov/seo-audit-skill
cp -r seo-audit-skill/seo-audit ~/.claude/skills/
```

**Claude Code — one project:**
```bash
cp -r seo-audit-skill/seo-audit <your-project>/.claude/skills/
```

## Use

```
/seo-audit https://example.uz
/seo-audit https://example.uz — report only, in Russian
```
Or just ask: *"Check the SEO of example.uz and fix it"*. Give repo access for code fixes.

## Author

Davlat — [REALCODERS IT SOLUTIONS](https://github.com/davlatfarruxov), Samarkand, Uzbekistan.

## License

MIT
