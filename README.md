<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ElvinRun | Digital Marketing & AI Automation Agency</title>
  <meta name="description" content="ElvinRun (ElvinGasana Quick Growth) is a Kigali-based digital marketing and AI automation agency offering Meta Ads, Google Ads, AI Lead Generation, and automated customer inquiry management." />
  <style>
    :root {
      --primary: #0f172a;
      --primary-light: #1e293b;
      --accent: #2563eb;
      --accent-hover: #1d4ed8;
      --accent-soft: #eff6ff;
      --whatsapp: #16a34a;
      --whatsapp-hover: #15803d;
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.65;
    }

    /* Navigation */
    header {
      background: rgba(255, 255, 255, 0.95);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      z-index: 100;
    }
    .nav-container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 1rem 1.5rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
    }
    .logo {
      font-size: 1.4rem;
      font-weight: 800;
      color: var(--primary);
      text-decoration: none;
      letter-spacing: -0.02em;
    }
    .logo span { color: var(--accent); }
    nav {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 1.5rem;
    }
    nav a {
      text-decoration: none;
      color: var(--text);
      font-weight: 500;
      font-size: 0.95rem;
      transition: color 0.2s;
    }
    nav a:hover { color: var(--accent); }
    .nav-cta {
      background: var(--primary);
      color: #ffffff !important;
      padding: 0.55rem 1.15rem;
      border-radius: 8px;
      font-weight: 600 !important;
      font-size: 0.9rem !important;
    }
    .nav-cta:hover { background: var(--accent); }

    /* Hero */
    .hero {
      background: radial-gradient(circle at top right, #1e3a8a 0%, #0f172a 65%);
      color: #ffffff;
      padding: 5.5rem 1.5rem 5rem;
      text-align: center;
    }
    .hero-inner { max-width: 820px; margin: 0 auto; }
    .badge {
      display: inline-block;
      background: rgba(37, 99, 235, 0.25);
      border: 1px solid rgba(96, 165, 250, 0.4);
      color: #93c5fd;
      padding: 0.4rem 1rem;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 1.25rem;
      letter-spacing: 0.03em;
    }
    .hero h1 {
      font-size: 2.75rem;
      font-weight: 800;
      line-height: 1.15;
      margin-bottom: 1.25rem;
      letter-spacing: -0.02em;
    }
    .hero p {
      font-size: 1.15rem;
      color: #cbd5e1;
      margin-bottom: 2.25rem;
      max-width: 680px;
      margin-left: auto;
      margin-right: auto;
    }
    .hero-buttons {
      display: flex;
      justify-content: center;
      gap: 1rem;
      flex-wrap: wrap;
    }
    .btn {
      display: inline-block;
      background: var(--accent);
      color: #ffffff;
      padding: 0.9rem 1.85rem;
      border-radius: 8px;
      text-decoration: none;
      font-weight: 600;
      font-size: 1rem;
      transition: all 0.2s;
      box-shadow: 0 4px 14px rgba(37, 99, 235, 0.35);
    }
    .btn:hover { background: var(--accent-hover); transform: translateY(-1px); }
    .btn-outline {
      display: inline-block;
      background: rgba(255, 255, 255, 0.08);
      color: #ffffff;
      border: 1px solid rgba(255, 255, 255, 0.25);
      padding: 0.9rem 1.85rem;
      border-radius: 8px;
      text-decoration: none;
      font-weight: 600;
      font-size: 1rem;
      transition: all 0.2s;
    }
    .btn-outline:hover { background: rgba(255, 255, 255, 0.16); }

    /* Sections */
    section { max-width: 1120px; margin: 0 auto; padding: 4.5rem 1.5rem; }
    .section-header { text-align: center; max-width: 700px; margin: 0 auto 3rem; }
    .section-tag {
      color: var(--accent);
      font-weight: 700;
      font-size: 0.82rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      display: block;
      margin-bottom: 0.4rem;
    }
    h2 {
      font-size: 2rem;
      font-weight: 800;
      color: var(--primary);
      margin-bottom: 0.75rem;
      letter-spacing: -0.02em;
    }
    .section-subtitle { color: var(--muted); font-size: 1.05rem; }

    /* Services Grid */
    .grid-4 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(245px, 1fr));
      gap: 1.5rem;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 2rem;
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.03);
      transition: transform 0.2s, box-shadow 0.2s;
    }
    .card:hover {
      transform: translateY(-3px);
      box-shadow: 0 12px 24px rgba(15, 23, 42, 0.06);
    }
    .service-num {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 36px;
      height: 36px;
      background: var(--accent-soft);
      color: var(--accent);
      font-weight: 800;
      border-radius: 8px;
      font-size: 0.95rem;
      margin-bottom: 1.15rem;
    }
    .card h3 { font-size: 1.18rem; margin-bottom: 0.65rem; color: var(--primary); }
    .card p { color: var(--muted); font-size: 0.95rem; }

    /* Pricing Section */
    .pricing-wrapper {
      background: #f1f5f9;
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
    }
    .pricing-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 1.75rem;
      align-items: stretch;
    }
    .plan-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 2.25rem 2rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      position: relative;
      box-shadow: 0 4px 12px rgba(15, 23, 42, 0.04);
    }
    .plan-card.popular {
      border: 2px solid var(--accent);
      box-shadow: 0 16px 32px rgba(37, 99, 235, 0.12);
    }
    .popular-badge {
      position: absolute;
      top: -13px;
      left: 50%;
      transform: translateX(-50%);
      background: var(--accent);
      color: #ffffff;
      font-size: 0.75rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      padding: 0.25rem 0.9rem;
      border-radius: 999px;
      white-space: nowrap;
    }
    .plan-name {
      font-size: 1.25rem;
      font-weight: 800;
      color: var(--primary);
      margin-bottom: 0.35rem;
    }
    .plan-desc {
      font-size: 0.92rem;
      color: var(--muted);
      margin-bottom: 1.5rem;
      min-height: 2.8rem;
    }
    .plan-price {
      padding-bottom: 1.5rem;
      margin-bottom: 1.5rem;
      border-bottom: 1px solid var(--border);
    }
    .plan-price .amount {
      font-size: 2rem;
      font-weight: 800;
      color: var(--primary);
      letter-spacing: -0.02em;
    }
    .plan-price .period {
      font-size: 0.9rem;
      color: var(--muted);
      font-weight: 500;
    }
    .plan-price .setup {
      display: block;
      font-size: 0.85rem;
      color: var(--accent);
      font-weight: 600;
      margin-top: 0.3rem;
    }
    .plan-features {
      list-style: none;
      margin-bottom: 2rem;
      flex-grow: 1;
    }
    .plan-features li {
      position: relative;
      padding-left: 1.6rem;
      margin-bottom: 0.8rem;
      font-size: 0.94rem;
      color: var(--text);
    }
    .plan-features li::before {
      content: "✓";
      position: absolute;
      left: 0;
      color: var(--whatsapp);
      font-weight: 800;
    }
    .plan-btn {
      display: block;
      text-align: center;
      padding: 0.85rem 1.25rem;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.95rem;
      text-decoration: none;
      transition: all 0.2s;
      border: 1px solid var(--border);
      color: var(--primary);
      background: var(--bg);
    }
    .plan-btn:hover {
      background: var(--primary);
      color: #ffffff;
      border-color: var(--primary);
    }
    .plan-card.popular .plan-btn {
      background: var(--accent);
      color: #ffffff;
      border-color: var(--accent);
    }
    .plan-card.popular .plan-btn:hover {
      background: var(--accent-hover);
    }

    /* Add-on & Terms Bar */
    .addon-banner {
      margin-top: 2rem;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.5rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
    }
    .addon-banner h4 { color: var(--primary); font-size: 1.05rem; margin-bottom: 0.2rem; }
    .addon-banner p { color: var(--muted); font-size: 0.92rem; }
    .addon-price {
      font-weight: 800;
      color: var(--accent);
      font-size: 1.05rem;
      background: var(--accent-soft);
      padding: 0.5rem 1rem;
      border-radius: 8px;
    }
    .pricing-footnote {
      text-align: center;
      font-size: 0.85rem;
      color: var(--muted);
      margin-top: 1.5rem;
      max-width: 820px;
      margin-left: auto;
      margin-right: auto;
    }

    /* About Box */
    .about-box {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 2.25rem;
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.03);
    }
    .about-box p { margin-bottom: 1rem; font-size: 1.02rem; }
    .reg-pill {
      display: inline-block;
      margin-top: 0.5rem;
