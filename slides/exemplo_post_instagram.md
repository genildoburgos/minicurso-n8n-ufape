---
marp: true
theme: default
size: 1:1
paginate: false
backgroundColor: #0F172A
color: #F8FAFC
style: |
  @import url('https://fonts.googleapis.com/css2?family=Outfit:wght@400;600;800&family=Plus+Jakarta+Sans:wght@400;500;700&display=swap');

  /* Custom 1:1 Instagram Size definition inside CSS if not using default size directive */
  section {
    width: 1080px;
    height: 1080px;
    padding: 80px;
    font-family: 'Plus Jakarta Sans', sans-serif;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    background: radial-gradient(circle at 10% 20%, rgba(30, 41, 59, 1) 0%, rgba(15, 23, 42, 1) 90%);
  }

  h1 {
    font-family: 'Outfit', sans-serif;
    font-size: 64px;
    font-weight: 800;
    line-height: 1.1;
    margin: 0;
    background: linear-gradient(135deg, #38BDF8 0%, #818CF8 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  h2 {
    font-family: 'Outfit', sans-serif;
    font-size: 32px;
    color: #94A3B8;
    margin: 0 0 20px 0;
    text-transform: uppercase;
    letter-spacing: 2px;
    font-weight: 600;
  }

  p {
    font-size: 28px;
    line-height: 1.6;
    color: #CBD5E1;
    margin: 0 0 40px 0;
  }

  .highlight {
    color: #38BDF8;
    font-weight: 700;
  }

  /* SaaS Dashboard Mockup Card */
  .mockup-card {
    background: rgba(30, 41, 59, 0.7);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 24px;
    padding: 40px;
    box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.3), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
    backdrop-filter: blur(12px);
  }

  .badge {
    background: rgba(56, 189, 248, 0.15);
    color: #38BDF8;
    border: 1px solid rgba(56, 189, 248, 0.3);
    padding: 8px 16px;
    border-radius: 9999px;
    font-size: 20px;
    font-weight: 700;
    display: inline-block;
    margin-bottom: 20px;
  }

  .branding {
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
    padding-top: 30px;
    margin-top: 40px;
  }

  .logo {
    font-family: 'Outfit', sans-serif;
    font-size: 32px;
    font-weight: 800;
    color: #FFFFFF;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .logo-icon {
    width: 32px;
    height: 32px;
    background: linear-gradient(135deg, #38BDF8 0%, #818CF8 100%);
    border-radius: 8px;
    display: inline-block;
  }

  .handle {
    font-size: 24px;
    color: #64748B;
    font-weight: 500;
  }
---

<!-- POST 1 - NOVO RECURSO -->
<section>
  <div>
    <div class="badge">NOVIDADE NO SAAS</div>
    <h2>Automação de Leads</h2>
    <h1>Sincronize contatos em tempo real com n8n</h1>
  </div>

  <div class="mockup-card">
    <p>Conecte seus formulários web diretamente ao CRM em menos de <span class="highlight">2 minutos</span>, sem escrever uma única linha de código.</p>
  </div>

  <div class="branding">
    <div class="logo">
      <span class="logo-icon"></span>
      SaaSFlow
    </div>
    <div class="handle">@saasflow_app</div>
  </div>
</section>

---

<!-- POST 2 - DEPOIMENTO DE CLIENTE -->
<section style="background: radial-gradient(circle at 90% 10%, rgba(99, 102, 241, 0.15) 0%, rgba(15, 23, 42, 1) 70%);">
  <div>
    <div class="badge" style="background: rgba(129, 140, 248, 0.15); color: #818CF8; border-color: rgba(129, 140, 248, 0.3);">DEPOIMENTO</div>
    <h2>O que dizem os clientes</h2>
  </div>

  <div class="mockup-card" style="border-left: 6px solid #818CF8;">
    <p style="font-style: italic; font-size: 32px;">"Essa automação economizou mais de 15 horas semanais do nosso time de vendas. O suporte e a estabilidade são incríveis!"</p>
    <div style="display: flex; align-items: center; gap: 16px; margin-top: 20px;">
      <div style="width: 48px; height: 48px; background: #6366F1; border-radius: 50%;"></div>
      <div>
        <strong style="color: #FFFFFF; font-size: 24px; display: block;">Roberto Silva</strong>
        <span style="color: #64748B; font-size: 20px;">Diretor de Operações, TechCorp</span>
      </div>
    </div>
  </div>

  <div class="branding">
    <div class="logo">
      <span class="logo-icon" style="background: linear-gradient(135deg, #818CF8 0%, #6366F1 100%);"></span>
      SaaSFlow
    </div>
    <div class="handle">@saasflow_app</div>
  </div>
</section>
