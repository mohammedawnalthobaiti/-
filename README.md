[index.html.html](https://github.com/user-attachments/files/31283916/index.html.html)
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>استشارات المشتريات والعقود الحكومية</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Markazi+Text:wght@500;600;700&family=Tajawal:wght@300;400;500;700;900&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#1B2A4A;
    --ink-2:#233559;
    --paper:#F6F3EC;
    --paper-2:#EFEAE0;
    --brass:#A7823E;
    --brass-light:#C9A55C;
    --slate:#3A3F4B;
    --slate-light:#6B7280;
    --line:#D8D0BE;
    --white:#FFFDF9;
  }
  *{box-sizing:border-box;margin:0;padding:0;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--paper);
    color:var(--slate);
    font-family:'Tajawal',sans-serif;
    line-height:1.7;
    direction:rtl;
  }
  h1,h2,h3,.display{
    font-family:'Markazi Text','Tajawal',serif;
    color:var(--ink);
    font-weight:700;
  }
  a{color:inherit;text-decoration:none;}
  img{max-width:100%;display:block;}

  /* ===== letterhead / header ===== */
  header.letterhead{
    background:var(--ink);
    color:var(--paper);
    position:relative;
    overflow:hidden;
  }
  .letterhead-inner{
    max-width:1100px;
    margin:0 auto;
    padding:56px 24px 64px;
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:32px;
    flex-wrap:wrap;
  }
  .brand-block{max-width:600px;}
  .eyebrow{
    font-size:.8rem;
    letter-spacing:.12em;
    color:var(--brass-light);
    font-weight:700;
    margin-bottom:10px;
    text-transform:none;
  }
  .brand-block h1{
    color:var(--white);
    font-size:2.6rem;
    line-height:1.25;
    margin-bottom:14px;
  }
  .brand-block p{
    color:#C9CEDC;
    font-size:1.05rem;
    max-width:520px;
  }
  .seal{
    width:150px;
    height:150px;
    flex:none;
  }
  .letterhead-rule{
    position:absolute;
    bottom:0;left:0;right:0;
    height:6px;
    background:linear-gradient(90deg, var(--brass) 0%, var(--brass-light) 50%, var(--brass) 100%);
  }
  .credentials-strip{
    max-width:1100px;
    margin:-30px auto 0;
    padding:0 24px;
    position:relative;
    z-index:2;
  }
  .credentials-card{
    background:var(--white);
    border:1px solid var(--line);
    border-radius:4px;
    padding:22px 28px;
    display:flex;
    flex-wrap:wrap;
    gap:24px;
    justify-content:space-between;
    box-shadow:0 12px 28px -18px rgba(27,42,74,.35);
  }
  .cred-item{flex:1;min-width:180px;}
  .cred-item .num{
    font-family:'Markazi Text',serif;
    font-size:1.9rem;
    color:var(--brass);
    font-weight:700;
    line-height:1;
  }
  .cred-item .label{
    font-size:.85rem;
    color:var(--slate-light);
    margin-top:4px;
  }

  /* ===== section shell ===== */
  section{max-width:1100px;margin:0 auto;padding:64px 24px;}
  .section-head{margin-bottom:36px;text-align:center;}
  .section-head .eyebrow{color:var(--brass);}
  .section-head h2{font-size:2.1rem;}
  .section-head p{color:var(--slate-light);max-width:560px;margin:10px auto 0;}

  /* ===== services as articles ===== */
  .articles{
    display:flex;
    flex-direction:column;
    gap:0;
    border-top:1px solid var(--line);
  }
  .article{
    display:grid;
    grid-template-columns:110px 1fr auto;
    gap:20px;
    align-items:start;
    padding:28px 8px;
    border-bottom:1px solid var(--line);
    transition:background .2s ease;
  }
  .article:hover{background:var(--paper-2);}
  .article .madda{
    font-family:'Markazi Text',serif;
    font-size:1.15rem;
    color:var(--brass);
    font-weight:600;
    padding-top:4px;
    white-space:nowrap;
  }
  .article h3{
    font-size:1.25rem;
    margin-bottom:6px;
  }
  .article p{
    color:var(--slate-light);
    font-size:.95rem;
    max-width:560px;
  }
  .request-btn{
    align-self:center;
    background:var(--ink);
    color:var(--white);
    border:none;
    padding:11px 22px;
    border-radius:3px;
    font-family:'Tajawal',sans-serif;
    font-size:.9rem;
    font-weight:700;
    cursor:pointer;
    white-space:nowrap;
    transition:background .2s ease, transform .15s ease;
  }
  .request-btn:hover{background:var(--brass);transform:translateY(-1px);}

  /* ===== direct contact section ===== */
  .contact-band{
    background:var(--ink-2);
    color:var(--paper);
  }
  .contact-band .inner{
    max-width:1100px;margin:0 auto;padding:56px 24px;
    display:flex;flex-wrap:wrap;gap:28px;justify-content:space-between;align-items:center;
  }
  .contact-band h2{color:var(--white);font-size:1.7rem;margin-bottom:8px;}
  .contact-band p{color:#C9CEDC;max-width:460px;}
  .contact-links{display:flex;gap:14px;flex-wrap:wrap;}
  .contact-links a{
    display:inline-flex;align-items:center;gap:8px;
    background:var(--white);color:var(--ink);
    padding:12px 20px;border-radius:3px;font-weight:700;font-size:.92rem;
    transition:background .2s ease;
  }
  .contact-links a.secondary{background:transparent;color:var(--white);border:1px solid #4B5A7D;}
  .contact-links a:hover{background:var(--brass-light);}

  footer{
    text-align:center;padding:28px 24px;color:var(--slate-light);font-size:.85rem;
  }

  /* ===== modal ===== */
  .overlay{
    position:fixed;inset:0;background:rgba(27,42,74,.55);
    display:none;align-items:center;justify-content:center;
    z-index:50;padding:20px;
  }
  .overlay.open{display:flex;}
  .modal{
    background:var(--white);
    width:100%;max-width:460px;
    border-radius:6px;
    padding:32px;
    position:relative;
    box-shadow:0 30px 60px -20px rgba(0,0,0,.4);
    border-top:5px solid var(--brass);
    max-height:90vh;
    overflow-y:auto;
  }
  .modal .close{
    position:absolute;top:14px;left:14px;
    background:none;border:none;font-size:1.4rem;color:var(--slate-light);cursor:pointer;
  }
  .modal .eyebrow{color:var(--brass);}
  .modal h3{font-size:1.4rem;margin-bottom:4px;}
  .modal .service-name{color:var(--slate-light);font-size:.9rem;margin-bottom:20px;}
  .field{margin-bottom:16px;}
  .field label{display:block;font-size:.85rem;font-weight:700;color:var(--ink);margin-bottom:6px;}
  .field input, .field textarea{
    width:100%;
    border:1px solid var(--line);
    border-radius:3px;
    padding:11px 12px;
    font-family:'Tajawal',sans-serif;
    font-size:.92rem;
    background:var(--paper);
    color:var(--slate);
  }
  .field textarea{resize:vertical;min-height:80px;}
  .field input:focus, .field textarea:focus{outline:2px solid var(--brass-light);outline-offset:1px;}
  .modal-actions{display:flex;flex-direction:column;gap:10px;margin-top:22px;}
  .send-btn{
    background:#25D366;color:#fff;border:none;padding:13px;border-radius:3px;
    font-weight:700;font-size:.95rem;cursor:pointer;display:flex;align-items:center;justify-content:center;gap:8px;
  }
  .send-btn.mail{background:var(--ink);}
  .send-btn:hover{filter:brightness(1.05);}
  .hint{font-size:.78rem;color:var(--slate-light);text-align:center;margin-top:6px;}

  @media (max-width:640px){
    .article{grid-template-columns:1fr;gap:10px;}
    .article .madda{order:-1;}
    .request-btn{width:100%;}
    .brand-block h1{font-size:2rem;}
    .letterhead-inner{flex-direction:column-reverse;text-align:center;align-items:center;}
    .brand-block p{margin:0 auto;}
  }
  :focus-visible{outline:2px solid var(--brass);outline-offset:2px;}
</style>
</head>
<body>

<header class="letterhead">
  <div class="letterhead-inner">
    <div class="brand-block">
      <div class="eyebrow">مستشار معتمد — أنظمة المنافسات والمشتريات الحكومية</div>
      <h1>استشارات متخصصة في إدارة المشتريات والعقود الحكومية</h1>
      <p>خبرة تتجاوز خمس سنوات في تطبيق نظام المنافسات والمشتريات الحكومية ومنصة اعتماد، لدعم الجهات الحكومية والمنشآت في بناء منظومة تعاقدية سليمة ومتوافقة نظاماً.</p>
    </div>
    <svg class="seal" viewBox="0 0 150 150" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="ختم الاستشارات">
      <circle cx="75" cy="75" r="70" fill="none" stroke="#C9A55C" stroke-width="1.5"/>
      <circle cx="75" cy="75" r="60" fill="none" stroke="#C9A55C" stroke-width="1"/>
      <path id="circlePath" fill="none" d="M 75,75 m -50,0 a 50,50 0 1,1 100,0 a 50,50 0 1,1 -100,0"/>
      <text font-family="Tajawal" font-size="9.5" fill="#C9A55C" letter-spacing="1.5">
        <textPath href="#circlePath" startOffset="2%">اعتماد ⋆ المنافسات والمشتريات الحكومية ⋆ استشارات ⋆</textPath>
      </text>
      <text x="75" y="70" text-anchor="middle" font-family="Markazi Text" font-size="17" fill="#F6F3EC" font-weight="700">مشتريات</text>
      <text x="75" y="90" text-anchor="middle" font-family="Markazi Text" font-size="17" fill="#F6F3EC" font-weight="700">وعقود</text>
    </svg>
  </div>
  <div class="letterhead-rule"></div>
</header>

<div class="credentials-strip">
  <div class="credentials-card">
    <div class="cred-item">
      <div class="num">+5</div>
      <div class="label">سنوات خبرة في العقود والمشتريات الحكومية</div>
    </div>
    <div class="cred-item">
      <div class="num">اعتماد</div>
      <div class="label">إلمام تطبيقي كامل بمنصة اعتماد</div>
    </div>
    <div class="cred-item">
      <div class="num">قانون</div>
      <div class="label">خلفية أكاديمية قانونية ودراسات عليا</div>
    </div>
    <div class="cred-item">
      <div class="num">CIPS</div>
      <div class="label">مسار مهني معتمد في إدارة المشتريات</div>
    </div>
  </div>
</div>

<section id="services">
  <div class="section-head">
    <div class="eyebrow">الخدمات الاستشارية</div>
    <h2>اختر الخدمة التي تحتاجها</h2>
    <p>كل خدمة أدناه تُقدَّم وفق منهجية موثقة تتوافق مع نظام المنافسات والمشتريات الحكومية ولائحته التنفيذية.</p>
  </div>

  <div class="articles" id="articlesList"></div>
</section>

<div class="contact-band">
  <div class="inner">
    <div>
      <h2>تفضّل استشارة مباشرة؟</h2>
      <p>تواصل مباشرة عبر واتساب أو البريد الإلكتروني، وسيتم الرد خلال أوقات العمل.</p>
    </div>
    <div class="contact-links">
      <a href="https://wa.me/966505579770" target="_blank" rel="noopener">واتساب: 966505579770+</a>
      <a class="secondary" href="mailto:mohammedam159@gmail.com">mohammedam159@gmail.com</a>
    </div>
  </div>
</div>

<footer>
  © <span id="year"></span> استشارات المشتريات والعقود الحكومية — الرياض، المملكة العربية السعودية
</footer>

<!-- Modal -->
<div class="overlay" id="overlay">
  <div class="modal">
    <button class="close" id="closeModal" aria-label="إغلاق">×</button>
    <div class="eyebrow">طلب خدمة</div>
    <h3 id="modalServiceTitle">اسم الخدمة</h3>
    <div class="service-name" id="modalServiceDesc"></div>

    <div class="field">
      <label for="fName">الاسم</label>
      <input type="text" id="fName" placeholder="اسمك الكامل">
    </div>
    <div class="field">
      <label for="fEntity">الجهة / الشركة (اختياري)</label>
      <input type="text" id="fEntity" placeholder="اسم الجهة أو المنشأة">
    </div>
    <div class="field">
      <label for="fDetails">تفاصيل الطلب</label>
      <textarea id="fDetails" placeholder="اذكر تفاصيل مختصرة عن طلبك..."></textarea>
    </div>

    <div class="modal-actions">
      <button class="send-btn" id="sendWhatsapp">إرسال الطلب عبر واتساب</button>
      <button class="send-btn mail" id="sendEmail">إرسال الطلب عبر البريد الإلكتروني</button>
    </div>
    <div class="hint">سيتم فتح واتساب أو برنامج البريد لديك برسالة معبأة مسبقاً بتفاصيل طلبك.</div>
  </div>
</div>

<script>
  document.getElementById('year').textContent = new Date().getFullYear();

  const WHATSAPP_NUMBER = "966505579770";
  const EMAIL_ADDRESS = "mohammedam159@gmail.com";

  const services = [
    {
      title: "مراجعة كراسة الشروط والمواصفات",
      desc: "مراجعة فنية ونظامية لكراسة الشروط والمواصفات قبل الطرح، للتأكد من توافقها مع نظام المنافسات والمشتريات الحكومية وتجنّب الثغرات التعاقدية."
    },
    {
      title: "مراجعة العرض الفني والمالي",
      desc: "تدقيق العروض المقدَّمة من الناحية الفنية والمالية ومطابقتها لمتطلبات الكراسة قبل التقديم أو قبل الترسية."
    },
    {
      title: "تصميم نماذج لإدارة المشتريات والعقود",
      desc: "بناء نماذج عملية جاهزة للاستخدام تغطي دورة المشتريات والعقود، من الطلب حتى الإقفال."
    },
    {
      title: "تطوير نموذج تشغيلي لإدارة المشتريات والعقود",
      desc: "تصميم نموذج تشغيلي متكامل يربط بين مراحل العمل الفعلية داخل إدارة المشتريات والعقود لتسهيل التنفيذ اليومي."
    },
    {
      title: "تطوير سياسات إدارة المشتريات والعقود",
      desc: "صياغة سياسات مؤسسية واضحة تحكم عمل إدارة المشتريات والعقود وتتوافق مع الأنظمة واللوائح ذات العلاقة."
    },
    {
      title: "تطوير الدليل الإجرائي لإدارة المشتريات والعقود",
      desc: "إعداد دليل إجرائي مفصّل يوثّق خطوات العمل ومسؤولياتها داخل إدارة المشتريات والعقود."
    },
    {
      title: "استشارة في التظلم على قرار الترسية أو أي قرار سابق له",
      desc: "دعم فني ونظامي في إعداد ومتابعة التظلم على قرار الترسية أو أي قرار سابق له وفق الآلية المعتمدة."
    },
    {
      title: "استشارة أخرى",
      desc: "أي استفسار أو طلب استشاري آخر متعلق بالمشتريات والعقود الحكومية لا تشمله الخدمات أعلاه."
    }
  ];

  const arabicOrdinals = [
    "الأولى","الثانية","الثالثة","الرابعة","الخامسة","السادسة","السابعة","الثامنة","التاسعة","العاشرة"
  ];

  const list = document.getElementById('articlesList');
  services.forEach((s, i) => {
    const row = document.createElement('div');
    row.className = 'article';
    row.innerHTML = `
      <div class="madda">المادة ${arabicOrdinals[i] || (i+1)}</div>
      <div>
        <h3>${s.title}</h3>
        <p>${s.desc}</p>
      </div>
      <button class="request-btn" data-index="${i}">اطلب هذه الخدمة</button>
    `;
    list.appendChild(row);
  });

  const overlay = document.getElementById('overlay');
  const modalTitle = document.getElementById('modalServiceTitle');
  const modalDesc = document.getElementById('modalServiceDesc');
  let currentService = null;

  list.addEventListener('click', (e) => {
    const btn = e.target.closest('.request-btn');
    if (!btn) return;
    const idx = btn.dataset.index;
    currentService = services[idx];
    modalTitle.textContent = currentService.title;
    modalDesc.textContent = currentService.desc;
    document.getElementById('fName').value = '';
    document.getElementById('fEntity').value = '';
    document.getElementById('fDetails').value = '';
    overlay.classList.add('open');
  });

  document.getElementById('closeModal').addEventListener('click', () => overlay.classList.remove('open'));
  overlay.addEventListener('click', (e) => { if (e.target === overlay) overlay.classList.remove('open'); });

  function buildMessage(){
    const name = document.getElementById('fName').value.trim() || "غير محدد";
    const entity = document.getElementById('fEntity').value.trim() || "غير محدد";
    const details = document.getElementById('fDetails').value.trim() || "لا توجد تفاصيل إضافية";
    return `السلام عليكم،\n\nأرغب في طلب الخدمة التالية:\n${currentService.title}\n\nالاسم: ${name}\nالجهة/الشركة: ${entity}\nتفاصيل الطلب: ${details}`;
  }

  document.getElementById('sendWhatsapp').addEventListener('click', () => {
    const msg = encodeURIComponent(buildMessage());
    window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${msg}`, '_blank');
  });

  document.getElementById('sendEmail').addEventListener('click', () => {
    const subject = encodeURIComponent(`طلب خدمة: ${currentService.title}`);
    const body = encodeURIComponent(buildMessage());
    window.location.href = `mailto:${EMAIL_ADDRESS}?subject=${subject}&body=${body}`;
  });

  document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') overlay.classList.remove('open');
  });
</script>
</body>
</html>
