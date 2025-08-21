import React from "react";
import { motion } from "framer-motion";
import { ArrowDownToLine, Mail, Phone, MapPin, ExternalLink, Download, Film, PenTool, ScrollText, Sparkles } from "lucide-react";

// One‑page, dark cinematic portfolio. TailwindCSS + Framer Motion. Default export a React component.

const Section = ({ id, title, subtitle, children }: { id: string; title: string; subtitle?: string; children: React.ReactNode }) => (
  <section id={id} className="max-w-6xl mx-auto px-5 md:px-8 py-16 md:py-24">
    <motion.div initial={{ opacity: 0, y: 20 }} whileInView={{ opacity: 1, y: 0 }} viewport={{ once: true }} transition={{ duration: 0.6 }}>
      <h2 className="text-3xl md:text-4xl font-semibold tracking-tight text-white/95">{title}</h2>
      {subtitle && <p className="text-white/60 mt-2 max-w-3xl">{subtitle}</p>}
      <div className="mt-8">{children}</div>
    </motion.div>
  </section>
);

const Card = ({ children }: { children: React.ReactNode }) => (
  <div className="rounded-2xl bg-white/5 backdrop-blur border border-white/10 shadow-xl p-6 md:p-8 hover:bg-white/10 transition">
    {children}
  </div>
);

export default function Portfolio() {
  return (
    <div className="min-h-screen w-full bg-[#0a0c10] text-white">
      {/* Gradient + grid background */}
      <div className="fixed inset-0 -z-10">
        <div className="absolute inset-0 bg-[radial-gradient(60%_40%_at_50%_-10%,#0ea5e9_0%,transparent_60%)] opacity-20"/>
        <div className="absolute inset-0 bg-[radial-gradient(40%_25%_at_80%_10%,#ef4444_0%,transparent_60%)] opacity-10"/>
        <div className="absolute inset-0 bg-[linear-gradient(rgba(255,255,255,0.04)_1px,transparent_1px),linear-gradient(90deg,rgba(255,255,255,0.04)_1px,transparent_1px)] bg-[size:24px_24px]" />
      </div>

      {/* NAV */}
      <header className="sticky top-0 z-20 backdrop-blur bg-[#0a0c10]/70 border-b border-white/10">
        <div className="max-w-6xl mx-auto px-5 md:px-8 h-14 flex items-center justify-between">
          <div className="flex items-center gap-2">
            <Film className="w-5 h-5" />
            <span className="font-semibold tracking-wide">DSK • Portfolio</span>
          </div>
          <nav className="hidden md:flex items-center gap-6 text-sm text-white/80">
            <a href="#about" className="hover:text-white">About</a>
            <a href="#skills" className="hover:text-white">Skills</a>
            <a href="#projects" className="hover:text-white">Projects</a>
            <a href="#contact" className="hover:text-white">Contact</a>
          </nav>
        </div>
      </header>

      {/* HERO */}
      <section className="max-w-6xl mx-auto px-5 md:px-8 pt-16 md:pt-24 pb-8">
        <motion.div initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.7 }} className="grid md:grid-cols-12 gap-6 md:gap-10 items-center">
          <div className="md:col-span-7">
            <div className="inline-flex items-center gap-2 text-xs uppercase tracking-widest text-cyan-300/90 bg-cyan-300/10 border border-cyan-300/20 rounded-full px-3 py-1">
              <Sparkles className="w-3.5 h-3.5"/>
              Creative AI Video • Storytelling
            </div>
            <h1 className="mt-4 text-4xl md:text-6xl font-extrabold leading-[1.1]">
              Dusi Sai Kumar
            </h1>
            <p className="mt-4 text-white/70 md:text-lg max-w-2xl">
              Content Writer & Storyteller (2+ yrs) blending cinema‑level narratives with AI tools to craft impactful video stories. Focused on Telugu & English scripts, dialogue, and AI‑assisted visuals.
            </p>
            <div className="mt-6 flex flex-wrap items-center gap-3">
              <a
                href="sandbox:/mnt/data/Dusi_Sai_Kumar_CV.pdf"
                className="inline-flex items-center gap-2 rounded-2xl px-4 py-2 bg-white text-black font-medium hover:opacity-90"
              >
                <Download className="w-4 h-4"/> Download CV (PDF)
              </a>
              <a
                href="sandbox:/mnt/data/Dusi_Sai_Kumar_Portfolio.pdf"
                className="inline-flex items-center gap-2 rounded-2xl px-4 py-2 bg-red-500/90 hover:bg-red-500 text-white font-medium"
              >
                <ArrowDownToLine className="w-4 h-4"/> Portfolio (PDF)
              </a>
              <a
                href="#contact"
                className="inline-flex items-center gap-2 rounded-2xl px-4 py-2 border border-white/20 hover:bg-white/10"
              >
                <ExternalLink className="w-4 h-4"/> Contact
              </a>
            </div>
          </div>
          <div className="md:col-span-5">
            <Card>
              <div className="grid gap-4">
                <div className="flex items-center gap-3">
                  <MapPin className="w-5 h-5 text-white/80"/>
                  <span className="text-white/80">Srikakulam, India</span>
                </div>
                <div className="flex items-center gap-3">
                  <Phone className="w-5 h-5 text-white/80"/>
                  <span className="text-white/80">+91 83743 86077</span>
                </div>
                <div className="flex items-center gap-3">
                  <Mail className="w-5 h-5 text-white/80"/>
                  <a href="mailto:stephen9378p@gmail.com" className="text-cyan-300 hover:underline">stephen9378p@gmail.com</a>
                </div>
                <div className="pt-2 text-sm text-white/60">
                  Available for: Creative AI Video Specialist Internship • Scriptwriting • AI video concepts
                </div>
              </div>
            </Card>
          </div>
        </motion.div>
      </section>

      {/* ABOUT */}
      <Section id="about" title="About Me" subtitle="Cinema‑first storytelling • AI‑powered creativity">
        <Card>
          <p className="text-white/80 leading-relaxed">
            I craft compelling narratives, scripts, and mass+class dialogues, and I enjoy turning complex topics into engaging visual stories. Currently exploring AI‑assisted workflows to ideate, prototype, and iterate cinematic sequences faster while keeping the soul of storytelling intact.
          </p>
        </Card>
      </Section>

      {/* SKILLS */}
      <Section id="skills" title="Core Skills" subtitle="Tools, strengths, and what I bring to teams">
        <div className="grid md:grid-cols-3 gap-5">
          <Card>
            <div className="flex items-center gap-3 mb-3">
              <Film className="w-5 h-5"/>
              <h3 className="text-lg font-semibold">AI & Video</h3>
            </div>
            <ul className="list-disc list-inside text-white/80 space-y-1">
              <li>Runway (gen-vid, motion guidance)</li>
              <li>Prompting for cinematic movement</li>
              <li>Shot ideation & lookdev</li>
            </ul>
          </Card>
          <Card>
            <div className="flex items-center gap-3 mb-3">
              <ScrollText className="w-5 h-5"/>
              <h3 className="text-lg font-semibold">Writing</h3>
            </div>
            <ul className="list-disc list-inside text-white/80 space-y-1">
              <li>Scriptwriting & dialogue (Telugu/English)</li>
              <li>Storyboarding & narrative design</li>
              <li>VO drafting & pacing</li>
            </ul>
          </Card>
          <Card>
            <div className="flex items-center gap-3 mb-3">
              <PenTool className="w-5 h-5"/>
              <h3 className="text-lg font-semibold">Content</h3>
            </div>
            <ul className="list-disc list-inside text-white/80 space-y-1">
              <li>YouTube scripts & explainers</li>
              <li>Research‑driven outlines</li>
              <li>Mass + class tone crafting</li>
            </ul>
          </Card>
        </div>
      </Section>

      {/* PROJECTS */}
      <Section id="projects" title="Featured Projects" subtitle="Selected writing & AI‑assisted storytelling">
        <div className="grid md:grid-cols-2 gap-5">
          <Card>
            <h3 className="text-xl font-semibold">ZED: Part 1 — Curse of the Bloodstone (2025)</h3>
            <p className="text-white/70 mt-2">Feature‑length Telugu screenplay with 30+ scenes, mass+class tone, mystery escalation, and AI‑ready prompts for camera and VO.</p>
            <ul className="list-disc list-inside text-white/80 mt-3 space-y-1">
              <li>Full dialogue screenplay</li>
              <li>Teaser VO scripts with SFX timings</li>
              <li>Shot prompt sheets for AI prototyping</li>
            </ul>
          </Card>
          <Card>
            <h3 className="text-xl font-semibold">రక్తంలో రాయి (Rakthamlo Raayi) — Feature Concept</h3>
            <p className="text-white/70 mt-2">Hero‑centric emotional action drama around a sacred diamond. Single‑timeline, intense climax, and strong romance thread.</p>
            <ul className="list-disc list-inside text-white/80 mt-3 space-y-1">
              <li>Story blueprint & scene beats</li>
              <li>Motivational mine‑fight sequence</li>
              <li>Villain reveal crafted for impact</li>
            </ul>
          </Card>
          <Card>
            <h3 className="text-xl font-semibold">TOXIC:ISM — Web Series</h3>
            <p className="text-white/70 mt-2">Youth‑focused redemption series with 30‑minute episode screenplay, camera notes, and BGM cues.</p>
            <ul className="list-disc list-inside text-white/80 mt-3 space-y-1">
              <li>2‑minute conversational scenes</li>
              <li>Camera shot lists & cues</li>
              <li>Mass + class dialogue style</li>
            </ul>
          </Card>
          <Card>
            <h3 className="text-xl font-semibold">YouTube Narratives — History & Current Affairs</h3>
            <p className="text-white/70 mt-2">Explainer scripts on Srikakulam history, Wayanad landslides (2024), Israel–Iran crisis, and more in Telugu narrative style.</p>
            <ul className="list-disc list-inside text-white/80 mt-3 space-y-1">
              <li>Research → outline → VO drafts</li>
              <li>Story‑first, audience‑centric flow</li>
              <li>Clarity with cinematic pacing</li>
            </ul>
          </Card>
        </div>
      </Section>

      {/* CONTACT */}
      <Section id="contact" title="Contact" subtitle="Reach out for internships, writing, and AI video collabs">
        <Card>
          <div className="grid md:grid-cols-3 gap-6">
            <div className="flex items-center gap-3">
              <Mail className="w-5 h-5"/>
              <a href="mailto:stephen9378p@gmail.com" className="hover:underline">stephen9378p@gmail.com</a>
            </div>
            <div className="flex items-center gap-3">
              <Phone className="w-5 h-5"/>
              <span>+91 83743 86077</span>
            </div>
            <div className="flex items-center gap-3">
              <MapPin className="w-5 h-5"/>
              <span>Srikakulam, India</span>
            </div>
          </div>
          <div className="mt-6 text-sm text-white/60">
            Prefer a PDF? Use the buttons above to download my CV & Portfolio.
          </div>
        </Card>
      </Section>

      <footer className="py-10 text-center text-white/50 text-sm">
        © {new Date().getFullYear()} Dusi Sai Kumar — Crafted with story, code, and coffee.
      </footer>
    </div>
  );
}
-
