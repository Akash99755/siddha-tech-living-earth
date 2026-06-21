# siddha-tech-living-earth
Siddha-Tech / Living Eart
{
  "project_name": "Siddha-Tech / Living Earth",
  "theme": "Dark Theme",
  "archetype": "Archetype 5 (Luxury) infused with Archetype 1 (Organic) elements",
  "emotional_tone": "Ancient, profound, cinematic, futuristic, grounded, sacred.",
  "colors": {
    "background": "#050505",
    "surface": "#0C0B0A",
    "surface_glass": "rgba(255, 255, 255, 0.03)",
    "primary": "#D4AF37",
    "secondary": "#E05D3A",
    "text": {
      "primary": "#F3F2EF",
      "secondary": "#A19D94",
      "accent": "#C5A059"
    },
    "border": "rgba(255, 255, 255, 0.08)"
  },
  "typography": {
    "headings": {
      "font_family": "'Cormorant Garamond', serif",
      "weights": ["300", "400", "600", "700"],
      "classes": "font-serif tracking-tight leading-none"
    },
    "body": {
      "font_family": "'Satoshi', sans-serif",
      "weights": ["300", "400", "500"],
      "classes": "font-sans tracking-normal leading-relaxed text-base"
    },
    "accents": {
      "font_family": "'Cormorant Garamond', serif",
      "weights": ["400", "600"],
      "classes": "font-serif uppercase tracking-[0.2em] text-xs"
    }
  },
  "layout": {
    "spacing_scale": "p-4, p-8, p-12, p-24, p-32",
    "grid_system": "Bento grids (Mode A) for landing/vision sections, dense structured grids (Mode B) for the Admin Dashboard.",
    "border_radius": "rounded-none to rounded-sm (max 4px) to retain an architectural, brutalist, monolithic elegance."
  },
  "surfaces": {
    "cards": "Flat background (#0C0B0A), 1px subtle border (border-white/10), no shadow. On hover: border-white/30 and subtle text glow.",
    "glassmorphism": "bg-white/5 backdrop-blur-2xl border-white/10 for sticky navs, floating modals, and video overlays.",
    "form_elements": "Transparent backgrounds with bottom border only (border-white/20), focus: border-primary (Gold)."
  },
  "motion": {
    "transitions": "transition: all 0.6s cubic-bezier(0.16, 1, 0.3, 1)",
    "hover_effects": "Subtle scale up (1.02), border color shift to gold, opacity reveal.",
    "scroll_effects": "Use lenis for smooth momentum scrolling. Parallax on hero images to create cinematic depth."
  },
  "components": {
    "buttons": "Square edges, border-white/20, bg-transparent, text-primary. Hover: bg-white/10 text-white. Use data-testid on all interactive buttons.",
    "forms": "Shadcn-based, heavily customized to strip generic tech-UI. Remove rounded corners. Inputs have transparent bg and stark bottom borders.",
    "knowledge_base": "Notion/Are.na style layout. Sidebar index on the left (fixed/sticky), massive editorial typography content area on the right. Minimal UI framing, content is king.",
    "admin_dashboard": "Strict data density. Table layout for startup submissions. Actions: Approve/Reject.",
    "video_player": "Full width, cinematic aspect ratio (21:9). No default controls, custom play button overlay centering the layout."
  },
  "images": [
    {
      "category": "Hero Background / Cosmic Tech",
      "url": "https://images.unsplash.com/photo-1516331138075-f3adc1e149cd?crop=entropy&cs=srgb&fm=jpg&ixid=M3w3NDk1Nzd8MHwxfHNlYXJjaHwxfHxkZWVwJTIwY29zbW9zJTIwc3RhcnN8ZW58MHx8fHwxNzgyMDQ0NDcyfDA&ixlib=rb-4.1.0&q=85",
      "description": "Nebula/Cosmos representing Siddha-Tech / Galactic Dharma.",
      "placement": "Homepage Hero Section (with bg-black/60 overlay for text contrast)"
    },
    {
      "category": "Sacred Architecture",
      "url": "https://images.unsplash.com/photo-1566915682737-3e97a7eed93b?crop=entropy&cs=srgb&fm=jpg&ixid=M3w4NjA2MDV8MHwxfHNlYXJjaHwyfHxhbmNpZW50JTIwdGVtcGxlJTIwYXJjaGl0ZWN0dXJlfGVufDB8fHx8MTc4MjA0NDQ3Mnww&ixlib=rb-4.1.0&q=85",
      "description": "Ancient stone temple architecture in dramatic lighting.",
      "placement": "Knowledge Base / Akashic Blueprint Section Cover"
    },
    {
      "category": "Regenerative Earth",
      "url": "https://images.unsplash.com/photo-1560493676-04071c5f467b?crop=entropy&cs=srgb&fm=jpg&ixid=M3w3NDk1ODB8MHwxfHNlYXJjaHwxfHxyZWdlbmVyYXRpdmUlMjBhZ3JpY3VsdHVyZSUyMGZhcm1pbmd8ZW58MHx8fHwxNzgyMDQ0NDcyfDA&ixlib=rb-4.1.0&q=85",
      "description": "Rows of green crops at sunset symbolizing agriculture.",
      "placement": "Register Your Idea / Startup Portal Hero Background"
    },
    {
      "category": "Eternal Flame / Ritual",
      "url": "https://images.pexels.com/photos/28746118/pexels-photo-28746118.jpeg",
      "description": "Vivid fire ritual flames in the dark.",
      "placement": "Vision / Manifesto Section highlighting transformation and energy."
    }
  ],
  "testing": {
    "attributes": "All interactive elements, forms, links, and buttons MUST include a data-testid attribute in kebab-case."
  },
  "instructions_to_main_agent": [
    "Install required fonts from Google Fonts: 'Cormorant Garamond' (serif) and use 'Satoshi' or a clean geometric sans via CDN/Fontshare for body tech text.",
    "Install 'lenis' for smooth scrolling.",
    "Implement a custom, purely typographic and high-contrast interface. Do NOT rely on standard Shadcn gray borders and rounded corners. Strip Vercel styling.",
    "The Knowledge Base (Akashic Blueprint) must have a split editorial layout: Sidebar index (Parts/Chapters) on the left, rich content area on the right.",
    "The 'Register Your Idea' form must include exactly these fields: founder name, email, phone, startup name, category, description, problem solved, stage (idea/prototype/launched), team size, funding needs, location, pitch deck upload.",
    "Implement an Admin Portal hidden under '/admin' with mocked auth for the single owner. It must feature startup submission management (approve/reject actions) and inline CMS text editing capabilities.",
    "Ensure all dark backgrounds feel deep and architectural. If possible, apply a subtle CSS noise/grain texture overlay.",
    "Generate .js and .jsx files, NOT .tsx."
  ]
