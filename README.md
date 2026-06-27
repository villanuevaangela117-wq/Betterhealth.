# Betterhealth.
This website layout is a responsive, single-page professional healthcare web portal engineered using modern front-end standards (HTML5, CSS3, JavaScript, and Bootstrap 5). It serves as a localized, evidence-based public health hub specifically tailored for users looking for verified medical facts or emergency services near Caloocan City.

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Better Health, Better Future | Professional Healthcare Portal</title>
    <link rel="icon" type="image/png" href="logo.png">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <link rel="stylesheet" href="styles.css">
</head>
<body>

    <div class="bg-danger text-white text-center py-2 sticky-top-emergency">
        <div class="container-fluid d-flex justify-content-center align-items-center flex-wrap">
            <span class="me-3 fw-bold"><i class="fa-solid fa-triangle-exclamation animate-pulse"></i> MEDICAL EMERGENCY?</span>
            <span class="me-3">National Hotline: <a href="tel:911" class="text-white fw-bold text-decoration-underline">911</a></span>
            <span>Philippine Red Cross: <a href="tel:143" class="text-white fw-bold text-decoration-underline">143</a></span>
        </div>
    </div>

    <nav class="navbar navbar-expand-lg navbar-dark bg-medical-dark sticky-top shadow-sm">
        <div class="container">
            <a class="navbar-brand d-flex align-items-center" href="#hero">
                <img src="logo.png" alt="Better Health Better Future Logo" class="nav-logo me-2">
                <span class="fw-bold tracking-tight">Better Health, <span class="text-info">Better Future</span></span>
            </a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#mainNavbar" aria-controls="mainNavbar" aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="mainNavbar">
                <ul class="navbar-nav ms-auto mb-2 mb-lg-0 fw-medium">
                    <li class="nav-item"><a class="nav-link" href="#hero">Home</a></li>
                    <li class="nav-item"><a class="nav-link" href="#articles">Verified Insights</a></li>
                    <li class="nav-item"><a class="nav-link" href="#firstaid">First Aid Guides</a></li>
                    <li class="nav-item"><a class="nav-link" href="#hospitals">Caloocan Directory</a></li>
                    <li class="nav-item"><a class="nav-link" href="#hotlines">Emergency Hotlines</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <header id="hero" class="hero-section text-white d-flex align-items-center">
        <div class="container position-relative z-3 text-center">
            <div class="row justify-content-center">
                <div class="col-lg-9">
                    <div class="mb-4">
                        <img src="logo.png" alt="Better Health, Better Future Shield" class="hero-centered-logo shadow-lg bg-white rounded-circle p-2">
                    </div>
                    <span class="badge bg-info text-dark mb-3 px-3 py-2 rounded-pill fw-bold text-uppercase">Evidence-Based Clinical Wellness</span>
                    <h1 class="display-3 fw-extrabold mb-3 line-height-tight">Empowering Lives Through Scientific Truth</h1>
                    <p class="lead text-light mb-4 max-w-xl mx-auto">Access critical public health knowledge, localized directories for Caloocan medical emergencies, and quick-action first aid response algorithms curated directly from elite international and national medical scientists.</p>
                    <div class="d-flex justify-content-center gap-3 flex-wrap">
                        <a href="#articles" class="btn btn-info btn-lg px-4 py-3 fw-bold text-dark shadow-sm"><i class="fa-solid fa-book-medical me-2"></i>Read Verified Articles</a>
                        <a href="#firstaid" class="btn btn-outline-light btn-lg px-4 py-3 fw-bold"><i class="fa-solid fa-kit-medical me-2"></i>Emergency Guides</a>
                    </div>
                </div>
            </div>
        </div>
        <div class="hero-overlay"></div>
    </header>

    <section class="bg-medical-light py-4 border-bottom border-top">
        <div class="container">
            <div class="row align-items-center text-center text-md-start">
                <div class="col-md-3 mb-2 mb-md-0 d-flex align-items-center justify-content-center justify-content-md-start">
                    <i class="fa-solid fa-user-doctor text-primary fs-4 me-2"></i>
                    <h5 class="text-medical-dark fw-bold mb-0">Doctor Verified Fact:</h5>
                </div>
                <div class="col-md-9">
                    <p id="trivia-carousel-text" class="mb-0 text-secondary fst-italic fw-medium">Loading medical truth data matrix...</p>
                </div>
            </div>
        </div>
    </section>

    <section id="articles" class="py-5">
        <div class="container">
            <div class="text-center max-w-xl mx-auto mb-5">
                <h2 class="section-title text-medical-dark fw-bold">Verified Medical Insights & Public Health Bulletins</h2>
                <div class="title-divider mx-auto bg-info"></div>
                <p class="text-muted">Peer-reviewed updates and localized public health directives vetted by globally recognized scientific networks.</p>
            </div>

            <div class="row g-4">
                <div class="col-lg-4 col-md-6">
                    <div class="card h-100 border-0 shadow-sm custom-card">
                        <img src="https://images.unsplash.com/photo-1628348068343-c6a848d2b6dd?q=80&w=600&auto=format&fit=crop" class="card-img-top article-img" alt="Real medical professional taking blood pressure checking for hypertension">
                        <div class="card-body p-4">
                            <div class="d-flex justify-content-between align-items-center mb-3">
                                <span class="badge bg-primary-subtle text-primary px-3 py-2 fw-semibold">Cardiovascular Health</span>
                                <small class="text-muted">WHO • Sept 2024</small>
                            </div>
                            <h4 class="card-title text-medical-dark fw-bold mb-3">Hypertension: The Silent Global Epidemic</h4>
                            <p class="card-text text-secondary">An estimated 1.28 billion adults globally aged 30–79 live with hypertension. Shockingly, roughly 46% of these individuals are entirely unaware they have the condition because it rarely shows physical warnings until an acute cardiac stroke happens.</p>
                            <div class="border-top pt-3 mt-3">
                                <p class="small text-muted mb-0"><strong>Scientific Panel Guideline:</strong> Limit everyday sodium intake below 2,000 mg to safely preserve vascular wall elasticity over time.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="col-lg-4 col-md-6">
                    <div class="card h-100 border-0 shadow-sm custom-card">
                        <img src="https://images.unsplash.com/photo-1579152183423-aa1541590d68?q=80&w=600&auto=format&fit=crop" class="card-img-top article-img" alt="Medical laboratory equipment analyzing vector samples">
                        <div class="card-body p-4">
                            <div class="d-flex justify-content-between align-items-center mb-3">
                                <span class="badge bg-success-subtle text-success px-3 py-2 fw-semibold">Vector Control</span>
                                <small class="text-muted">DOH Philippines • 2025</small>
                            </div>
                            <h4 class="card-title text-medical-dark fw-bold mb-3">Defeating Dengue: The 5S Strategy</h4>
                            <p class="card-text text-secondary">Dengue remains endemic across tropical environments. The Philippine Department of Health mandates continuous localized community action to collapse the breeding vectors of the day-biting Aedes aegypti mosquitoes.</p>
                            <div class="border-top pt-3 mt-3">
                                <p class="small text-muted mb-0"><strong>DOH Protocol:</strong> 1. Search & destroy breeding vectors, 2. Self-protection, 3. Seek early medical care, 4. Say yes to fogging, 5. Sustain hydration.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="col-lg-4 col-md-12">
                    <div class="card h-100 border-0 shadow-sm custom-card">
                        <img src="https://images.unsplash.com/photo-1618961734760-466979ce35b0?q=80&w=600&auto=format&fit=crop" class="card-img-top article-img" alt="Real clinical professional prepping public health vaccine vial">
                        <div class="card-body p-4">
                            <div class="d-flex justify-content-between align-items-center mb-3">
                                <span class="badge bg-warning-subtle text-warning-emphasis px-3 py-2 fw-semibold">Immunology</span>
                                <small class="text-muted">CDC • Oct 2025</small>
                            </div>
                            <h4 class="card-title text-medical-dark fw-bold mb-3">The Architecture of Community Immunity</h4>
                            <p class="card-text text-secondary">Widespread immunization shields humanity via herd protection frameworks. Vaccines introduce dead or structural mimics of pathogenic targets, triggering safe B-cell memory production without causing severe underlying infection.</p>
                            <div class="border-top pt-3 mt-3">
                                <p class="small text-muted mb-0"><strong>Epidemiological Fact:</strong> Natural infection exposure variants carry a significantly higher statistical risk of multi-organ cellular injury compared to controlled vaccinations.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="firstaid" class="py-5 bg-medical-light">
        <div class="container">
            <div class="text-center max-w-xl mx-auto mb-5">
                <h2 class="section-title text-medical-dark fw-bold">Emergency First Aid Protocol Engine</h2>
                <div class="title-divider mx-auto bg-danger"></div>
                <p class="text-muted">Standard Operating Procedures sourced directly from the Philippine Red Cross clinical algorithms for real-time stabilizing treatment.</p>
            </div>

            <div class="row g-4 align-items-center">
                <div class="col-lg-7">
                    <div class="accordion shadow-sm border-0" id="firstAidAccordion">
                        <div class="accordion-item border-0 mb-3 rounded shadow-sm">
                            <h3 class="accordion-header" id="headingOne">
                                <button class="accordion-button fw-bold text-medical-dark" type="button" data-bs-toggle="collapse" data-bs-target="#collapseOne" aria-expanded="true" aria-controls="collapseOne">
                                    <i class="fa-solid fa-heart-crack text-danger me-2"></i> Adult CPR Protocol (No Pulse / Respiration)
                                </button>
                            </h3>
                            <div id="collapseOne" class="accordion-collapse collapse show" aria-labelledby="headingOne" data-bs-parent="#firstAidAccordion">
                                <div class="accordion-body text-secondary">
                                    <ol class="ps-3 step-list">
                                        <li><strong>Verify Environment Security:</strong> Ensure surroundings pose no instant threat to yourself or the casualty.</li>
                                        <li><strong>Check for Conscious Feedback:</strong> Tap shoulders firmly, shouting "Are you alright?"</li>
                                        <li><strong>Activate Emergency Systems:</strong> Order bystanders to immediately call <strong>911</strong> and locate an AED.</li>
                                        <li><strong>Initiate Compression Sequences:</strong> Place hands locked on the midpoint center of the chest lines. Depress smoothly to depths of 2–2.4 inches at rapid rates of 100–120 mechanical compressions per minute.</li>
                                        <li><strong>Maintain Execution Cycles:</strong> Deliver 30 crisp compressions paired with 2 rescue breaths until definitive medical operators take over.</li>
                                    </ol>
                                </div>
                            </div>
                        </div>

                        <div class="accordion-item border-0 mb-3 rounded shadow-sm">
                            <h3 class="accordion-header" id="headingTwo">
                                <button class="accordion-button collapsed fw-bold text-medical-dark" type="button" data-bs-toggle="collapse" data-bs-target="#collapseTwo" aria-expanded="false" aria-controls="collapseTwo">
                                    <i class="fa-solid fa-head-side-virus text-danger me-2"></i> Ischemic Stroke Detection (The F.A.S.T Protocol)
                                </button>
                            </h3>
                            <div id="collapseTwo" class="accordion-collapse collapse" aria-labelledby="headingTwo" data-bs-parent="#firstAidAccordion">
                                <div class="accordion-body text-secondary">
                                    <p>When a focal neurological event cuts off biological brain vascular access lines, instantly monitor for these markers:</p>
                                    <ul class="ps-3 stroke-list">
                                        <li><strong>F - Face Drooping:</strong> Ask the targeted person to smile. Inspect if one side descends unevenly.</li>
                                        <li><strong>A - Arm Weakness:</strong> Instruct them to elevate both arms horizontally. See if one drifts down.</li>
                                        <li><strong>S - Speech Issues:</strong> Ask them to recite basic words. Check for slurred or unintelligible pronunciation.</li>
                                        <li><strong>T - Time Critical Action:</strong> If any metric flags abnormal, secure specialized clinical care immediately. Note the exact initial time markers.</li>
                                    </ul>
                                </div>
                            </div>
                        </div>

                        <div class="accordion-item border-0 rounded shadow-sm">
                            <h3 class="accordion-header" id="headingThree">
                                <button class="accordion-button collapsed fw-bold text-medical-dark" type="button" data-bs-toggle="collapse" data-bs-target="#collapseThree" aria-expanded="false" aria-controls="collapseThree">
                                    <i class="fa-solid fa-fire-flame-curved text-danger me-2"></i> Thermal Burns Mitigation
                                </button>
                            </h3>
                            <div id="collapseThree" class="accordion-collapse collapse" aria-labelledby="headingThree" data-bs-parent="#firstAidAccordion">
                                <div class="accordion-body text-secondary">
                                    <ul class="ps-3 stroke-list">
                                        <li><strong>Cool Immediately:</strong> Irrigate burned dermis zones under cool, moving tap water loops for 10–20 straight minutes. <em>Never introduce ice cubes, oils, or home toothpastes.</em></li>
                                        <li><strong>Protect:</strong> Affix smooth, sterile non-adherent gauze bands loosely across wounds.</li>
                                        <li><strong>Prevent Shock:</strong> Keep the casualty stabilized and hydrated if conscious while awaiting professional evaluation.</li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="col-lg-5">
                    <div class="card border-0 overflow-hidden shadow position-relative text-white rounded-3">
                        <img src="https://images.unsplash.com/photo-1581056771107-24ca5f033842?q=80&w=600&auto=format&fit=crop" class="img-fluid object-fit-cover first-aid-card-img" alt="Emergency first responders and medical teams on real scene dispatch">
                        <div class="card-img-overlay d-flex flex-column justify-content-end p-4 first-aid-img-gradient">
                            <h4 class="fw-bold text-info"><i class="fa-solid fa-clock-rotate-left me-1"></i> The Golden Hour Law</h4>
                            <p class="small opacity-90 mb-0">In acute trauma medicine, the "Golden Hour" marks the critical initial 60 minutes following a stroke or cardiac collapse. Proper first aid within this window drops patient mortality indices by over 40%.</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="hospitals" class="py-5">
        <div class="container">
            <div class="text-center max-w-xl mx-auto mb-5">
                <h2 class="section-title text-medical-dark fw-bold">Verified Hospitals Near Caloocan City</h2>
                <div class="title-divider mx-auto bg-info"></div>
                <p class="text-muted">Real-world medical infrastructures operating 24/7 ER units within the South and North Caloocan geographic sectors.</p>
            </div>

            <div class="table-responsive shadow-sm rounded border">
                <table class="table table-hover align-middle mb-0 bg-white">
                    <thead class="bg-medical-dark text-white">
                        <tr>
                            <th scope="col" class="py-3 ps-4">Facility Name</th>
                            <th scope="col" class="py-3">Classification & Specialization</th>
                            <th scope="col" class="py-3">Physical Address Location</th>
                            <th scope="col" class="py-3 pe-4">Verified Contact Info</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td class="fw-bold text-medical-dark ps-4">Caloocan City Medical Center (South)</td>
                            <td><span class="badge bg-primary px-2 py-1">Government Level II</span> General Public ICU / Trauma Emergency</td>
                            <td>450 A. Mabini St, Poblacion, Caloocan City</td>
                            <td><a href="tel:+63283106401" class="text-decoration-none text-secondary fw-semibold"><i class="fa-solid fa-phone text-info me-1"></i> (02) 8310-6401</a></td>
                        </tr>
                        <tr>
                            <td class="fw-bold text-medical-dark ps-4">Dr. Jose N. Rodriguez Memorial Hospital (Tala)</td>
                            <td><span class="badge bg-success px-2 py-1">DOH Tertiary Level III</span> Infectious Disease / Advanced Surgery</td>
                            <td>Administration Site, Tala, North Caloocan City</td>
                            <td><a href="tel:+63289628010" class="text-decoration-none text-secondary fw-semibold"><i class="fa-solid fa-phone text-info me-1"></i> (02) 8962-8010</a></td>
                        </tr>
                        <tr>
                            <td class="fw-bold text-medical-dark ps-4">MCU - FDT Medical Foundation Hospital</td>
                            <td><span class="badge bg-purple text-white px-2 py-1" style="background-color: #6f42c1;">Private Level III University Hospital</span> Diagnostics / Specialized Pediatrics</td>
                            <td>EDSA, Grace Park, Caloocan City</td>
                            <td><a href="tel:+63283672031" class="text-decoration-none text-secondary fw-semibold"><i class="fa-solid fa-phone text-info me-1"></i> (02) 8367-2031</a></td>
                        </tr>
                        <tr>
                            <td class="fw-bold text-medical-dark ps-4">Camarin Doctors Hospital</td>
                            <td><span class="badge bg-primary px-2 py-1">Private Level II</span> 105-Bed OB-GYN / Laparoscopic Surgery</td>
                            <td>Camarin Road, Brgy 172, North Caloocan City</td>
                            <td><a href="tel:+63286420100" class="text-decoration-none text-secondary fw-semibold"><i class="fa-solid fa-phone text-info me-1"></i> (02) 8642-0100</a></td>
                        </tr>
                        <tr>
                            <td class="fw-bold text-medical-dark ps-4">Martinez Memorial Hospital</td>
                            <td><span class="badge bg-secondary px-2 py-1">Private Level II</span> General Medicine / 24-Hour Pharmacy</td>
                            <td>A. Mabini Street, Maypajo, Caloocan City</td>
                            <td><a href="tel:+63282888821" class="text-decoration-none text-secondary fw-semibold"><i class="fa-solid fa-phone text-info me-1"></i> (02) 8288-8821</a></td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </section>

    <section id="hotlines" class="py-5 bg-medical-dark text-white">
        <div class="container">
            <div class="text-center max-w-xl mx-auto mb-5">
                <h2 class="section-title text-info fw-bold">Critical Health Hotlines</h2>
                <div class="title-divider mx-auto bg-white"></div>
                <p class="text-light-muted">Store these validated hotlines onto physical cards or mobile networks for real-time dispatching access.</p>
            </div>

            <div class="row g-4 text-center">
                <div class="col-6 col-md-3">
                    <div class="p-4 bg-white bg-opacity-5 rounded border border-light border-opacity-10 hover-lift">
                        <i class="fa-solid fa-phone-flip text-info fs-1 mb-3"></i>
                        <h5 class="fw-bold fs-6">National Disaster (NDRRMC)</h5>
                        <p class="fw-bold text-white mb-2 fs-5">(02) 8911-5061</p>
                        <small class="text-light-muted d-block">Crisis Operations</small>
                    </div>
                </div>
                <div class="col-6 col-md-3">
                    <div class="p-4 bg-white bg-opacity-5 rounded border border-light border-opacity-10 hover-lift">
                        <i class="fa-solid fa-brain text-info fs-1 mb-3"></i>
                        <h5 class="fw-bold fs-6">Mental Health Hotline</h5>
                        <p class="fw-bold text-info mb-2 fs-5">1553</p>
                        <small class="text-light-muted d-block">24/7 DOH-NCMH Support</small>
                    </div>
                </div>
                <div class="col-6 col-md-3">
                    <div class="p-4 bg-white bg-opacity-5 rounded border border-light border-opacity-10 hover-lift">
                        <i class="fa-solid fa-droplet text-danger fs-1 mb-3"></i>
                        <h5 class="fw-bold fs-6">Red Cross Blood Center</h5>
                        <p class="fw-bold text-white mb-2 fs-5">1158</p>
                        <small class="text-light-muted d-block">Blood Supply Request</small>
                    </div>
                </div>
                <div class="col-6 col-md-3">
                    <div class="p-4 bg-white bg-opacity-5 rounded border border-light border-opacity-10 hover-lift">
                        <i class="fa-solid fa-hand-holding-hand text-info fs-1 mb-3"></i>
                        <h5 class="fw-bold fs-6">DOH Health Line</h5>
                        <p class="fw-bold text-white mb-2 fs-5">1555</p>
                        <small class="text-light-muted d-block">Epidemiological Support</small>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <footer class="bg-dark text-light py-5 border-top border-secondary border-opacity-20">
        <div class="container">
            <div class="row g-4 mb-4">
                <div class="col-lg-6">
                    <h5 class="fw-bold text-white mb-3"><i class="fa-solid fa-graduation-cap text-info me-2"></i>Vetted Reference Engine</h5>
                    <ul class="list-unstyled small text-light-muted lh-lg pe-3">
                        <li>• <strong class="text-white">World Health Organization (WHO).</strong> (September 2024). <em>Hypertension Fact Sheet Global Metrics Database.</em> <a href="https://www.who.int" target="_blank" class="text-info text-decoration-none">Source Link</a></li>
                        <li>• <strong class="text-white">Department of Health (DOH) Philippines.</strong> (2025). <em>National Dengue Vector Prevention Strategy Paper: Circular 4-A.</em> <a href="https://doh.gov.ph" target="_blank" class="text-info text-decoration-none">Source Link</a></li>
                        <li>• <strong class="text-white">Centers for Disease Control and Prevention (CDC).</strong> (October 2025). <em>Principles of Acquired Adaptive Immunity Systems via Antigen Vectoring.</em> <a href="https://www.cdc.gov" target="_blank" class="text-info text-decoration-none">Source Link</a></li>
                        <li>• <strong class="text-white">Philippine Red Cross (PRC).</strong> (2024). <em>Standard Emergency Cardiopulmonary Resuscitation Protocols & Guidelines Manual.</em> <a href="https://redcross.org.ph" target="_blank" class="text-info text-decoration-none">Source Link</a></li>
                    </ul>
                </div>
                <div class="col-lg-6">
                    <h5 class="fw-bold text-white mb-3">Medical Disclaimer</h5>
                    <p class="small text-light-muted mb-0">The materials displayed inside "Better Health, Better Future" are strictly optimized for public educational literacy and geographical triage context. These files do not constitute specialized clinical prescriptions or binding diagnostics. Always contact native emergency first responders (911) or your licensed practicing doctor if you are in physical distress.</p>
                </div>
            </div>
            <hr class="border-secondary border-opacity-30">
            <div class="d-flex flex-column flex-md-row justify-content-between align-items-center pt-2 small text-light-muted">
                <p class="mb-0">&copy; 2026 Better Health, Better Future. All Information Checked against Verified Empirical Literature.</p>
                <div class="d-flex gap-3 mt-2 mt-md-0">
                    <a href="#" class="text-light-muted text-decoration-none hover-white">Privacy Architecture</a>
                    <a href="#" class="text-light-muted text-decoration-none hover-white">Terms of Use</a>
                </div>
            </div>
        </div>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
    <script src="script.js"></script>
</body>
</html>

/* Color System Configuration Variables */
:root {
    --medical-dark: #0a2540;
    --medical-primary: #1e40af;
    --medical-secondary: #3b82f6;
    --medical-light: #ecf3fa; 
    --medical-bg-tint: #f8fafc;
}

/* Base Configuration Override */
html {
    scroll-behavior: smooth;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background-color: var(--medical-bg-tint);
    color: #334155;
    overflow-x: hidden;
}

/* Navbar Logo Adjustments */
.nav-logo {
    height: 32px;
    width: auto;
    object-fit: contain;
}

/* Sticky Element Height Layout Clears */
.bg-medical-dark {
    background-color: var(--medical-dark) !important;
}

.sticky-top-emergency {
    position: sticky;
    top: 0;
    z-index: 1040;
}

nav.sticky-top {
    top: 40px; 
}

@media (max-width: 767.98px) {
    nav.sticky-top {
        top: 64px; 
    }
}

/* Centered Logo Inside Hero Section */
.hero-centered-logo {
    width: 140px;
    height: 140px;
    object-fit: contain;
    animation: floatingLogo 4s ease-in-out infinite;
}

/* Hero Section Base Structuring */
.hero-section {
    background: url('https://images.unsplash.com/photo-1519494026892-80bbd2d6fd0d?q=80&w=2053&auto=format&fit=crop') no-repeat center center/cover;
    min-height: 90vh;
    position: relative;
    padding: 80px 0;
}

.hero-overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: linear-gradient(135deg, rgba(10, 37, 64, 0.96) 0%, rgba(30, 64, 175, 0.82) 100%);
    z-index: 1;
}

/* Real Photography Image Structural Uniformity */
.article-img {
    height: 220px;
    object-fit: cover;
}

.first-aid-card-img {
    height: 100%;
    min-height: 380px;
    object-fit: cover;
}

.first-aid-img-gradient {
    background: linear-gradient(to top, rgba(10, 37, 64, 0.95) 0%, rgba(10, 37, 64, 0.4) 70%, transparent 100%);
}

/* Medical Custom Card Hover Animations */
.custom-card {
    transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1), box-shadow 0.3s ease;
    border-radius: 12px;
    overflow: hidden;
}

.custom-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 15px 30px rgba(10, 37, 64, 0.12) !important;
}

/* Global Shared UI Components */
.title-divider {
    width: 60px;
    height: 4px;
    border-radius: 2px;
    margin-top: 15px;
    margin-bottom: 20px;
}

.bg-medical-light {
    background-color: var(--medical-light) !important;
}

.text-medical-dark {
    color: var(--medical-dark) !important;
}

.text-light-muted {
    color: #cbd5e1;
}

/* Interactivity Lift Classes */
.hover-lift {
    transition: transform 0.25s ease, background-color 0.25s ease;
}

.hover-lift:hover {
    transform: scale(1.03);
    background-color: rgba(255, 255, 255, 0.08) !important;
}

.hover-white:hover {
    color: #ffffff !important;
}

/* Animation Keyframes */
.animate-pulse {
    animation: alertPulse 2s infinite linear;
}

@keyframes alertPulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.4; }
}

@keyframes floatingLogo {
    0%, 100% { transform: translateY(0px); }
    50% { transform: translateY(-10px); }
}

/* Typography Enhancements */
.fw-extrabold { font-weight: 800; }
.tracking-tight { letter-spacing: -0.025em; }
.line-height-tight { line-height: 1.2; }

/**
 * Better Health, Better Future - Core Interactive Architecture
 * Optimized Framework for Verified Public Medical Infrastructure Data Delivery
 */

document.addEventListener('DOMContentLoaded', () => {
    
    // 1. Peer-Reviewed Professional Medical Trivia Data Array
    const verifiedTriviaBank = [
        "\"Antibiotics exclusively target and destroy bacterial structures, not viruses. Using them for common colds or flu strains is clinically ineffective and accelerates hazardous global antimicrobial resistance.\" — World Health Organization (WHO)",
        "\"Clinical datasets prove that administering chest compressions at a depth of 2 to 2.4 inches immediately following cardiac events improves patient survival rates by over double.\" — Philippine Red Cross Medical Directive",
        "\"Aedes aegypti mosquitoes, the primary biological carrier of the Dengue virus, breed exclusively in clean, stagnant pools of standing household water.\" — Department of Health (DOH) Vector Bulletin",
        "\"Frequent handwashing with regular surfactant soap mechanically breaks down the external protective lipid membranes of virus particles, neutralizing them more reliably than water alone.\" — Centers for Disease Control (CDC)"
    ];

    let currentTriviaIndex = 0;
    const triviaTextElement = document.getElementById('trivia-carousel-text');

    /**
     * Loops fluid transition updates to change display metrics within trivia panels
     */
    function rotateVerifiedTrivia() {
        if (!triviaTextElement) return;
        
        // Visual fade out transition effect
        triviaTextElement.style.opacity = 0;
        triviaTextElement.style.transition = 'opacity 0.4s ease-in-out';

        setTimeout(() => {
            currentTriviaIndex = (currentTriviaIndex + 1) % verifiedTriviaBank.length;
            triviaTextElement.textContent = verifiedTriviaBank[currentTriviaIndex];
            triviaTextElement.style.opacity = 1;
        }, 400);
    }

    // Initialize text contents immediately upon DOM load execution
    if (triviaTextElement) {
        triviaTextElement.textContent = verifiedTriviaBank[0];
        // Rotate every 9 seconds automatically
        setInterval(rotateVerifiedTrivia, 9000);
    }

    // 2. Clear Overlaps Smooth Navigation Scrolling Handler
    const explicitNavLinks = document.querySelectorAll('a[href^="#"]');
    
    explicitNavLinks.forEach(linkElement => {
        linkElement.addEventListener('click', function(event) {
            event.preventDefault();
            const targetedHashId = this.getAttribute('href');
            const targetedDOMNode = document.querySelector(targetedHashId);

            if (targetedDOMNode) {
                const emergencyBanner = document.querySelector('.sticky-top-emergency');
                const mainNavbar = document.querySelector('nav.sticky-top');
                
                let cumulativeOffset = 0;
                if (emergencyBanner) cumulativeOffset += emergencyBanner.offsetHeight;
                if (mainNavbar) cumulativeOffset += mainNavbar.offsetHeight;

                const nodeTopPosition = targetedDOMNode.getBoundingClientRect().top + window.scrollY;
                
                window.scrollTo({
                    top: nodeTopPosition - cumulativeOffset - 12, 
                    behavior: 'smooth'
                });

                // Auto-collapses responsive bootstrap mobile nav drawers when menu nodes are clicked
                const fluidNavbarToggler = document.querySelector('.navbar-toggler');
                const navbarCollapseContainer = document.querySelector('.navbar-collapse');
                
                if (navbarCollapseContainer && navbarCollapseContainer.classList.contains('show') && fluidNavbarToggler) {
                    fluidNavbarToggler.click();
                }
            }
        });
    });
});
