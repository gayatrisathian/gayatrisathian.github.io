<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gayatri Sathian - Strategy & Operations Leader</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet" crossorigin="anonymous">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <style>
        /* Ensure Font Awesome icons display properly */
        @import url('https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css');
        
        .fa, .fas, .far, .fab, .fal, .fad, .fat {
            font-family: "Font Awesome 6 Free", "Font Awesome 6 Pro", "Font Awesome 6 Brands", "Font Awesome 5 Free", "Font Awesome 5 Pro" !important;
            font-style: normal;
            font-variant: normal;
            text-rendering: auto;
            line-height: 1;
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
        }
        
        .fab {
            font-family: "Font Awesome 6 Brands", "Font Awesome 5 Brands" !important;
            font-weight: 400;
        }
        
        .fas {
            font-weight: 900;
        }
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #304145 0%, #bac7ce 50%, #bd3147 100%);
            min-height: 100vh;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        
        .hero {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 60px 40px;
            text-align: center;
            margin-bottom: 40px;
            box-shadow: 0 8px 32px rgba(31, 38, 135, 0.37);
            border: 1px solid rgba(255, 255, 255, 0.18);
        }
        
        .hero h1 {
            font-size: 3.5rem;
            color: white;
            margin-bottom: 10px;
            font-weight: 700;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }
        
        .hero .subtitle {
            font-size: 1.3rem;
            color: rgba(255, 255, 255, 0.9);
            margin-bottom: 20px;
        }
        
        .hero .description {
            font-size: 1.1rem;
            color: rgba(255, 255, 255, 0.8);
            max-width: 800px;
            margin: 0 auto 30px;
            line-height: 1.8;
        }
        
        .social-links {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 30px;
        }
        
        .social-links a {
            color: white;
            font-size: 1.8rem;
            transition: transform 0.3s, color 0.3s;
            padding: 15px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            width: 60px;
            height: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
            text-decoration: none;
            position: relative;
        }
        
        .social-links a:hover {
            transform: translateY(-5px) scale(1.1);
            background: rgba(255, 255, 255, 0.2);
        }
        
        .icon-symbol {
            font-size: 1.8rem;
            line-height: 1;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .section {
            background: white;
            margin-bottom: 30px;
            border-radius: 15px;
            padding: 40px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .section:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.15);
        }
        
        .section h2 {
            color: #304145;
            font-size: 2.2rem;
            margin-bottom: 30px;
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .section h2 i {
            font-size: 1.8rem;
        }
        
        .experience-item, .education-item, .internship-item {
            margin-bottom: 35px;
            padding: 25px;
            background: linear-gradient(145deg, #f5f7f7, #e8eded);
            border-radius: 12px;
            border-left: 5px solid #bd3147;
            transition: all 0.3s;
        }
        
        .experience-item:hover, .education-item:hover, .internship-item:hover {
            transform: translateX(10px);
            box-shadow: 0 8px 25px rgba(189, 49, 71, 0.15);
        }
        
        .company {
            color: #304145;
            font-size: 1.4rem;
            font-weight: 600;
            margin-bottom: 8px;
        }
        
        .role {
            color: #333;
            font-size: 1.2rem;
            font-weight: 500;
            margin-bottom: 8px;
        }
        
        .duration {
            color: #666;
            font-size: 1rem;
            margin-bottom: 15px;
            font-style: italic;
        }
        
        .achievements {
            list-style: none;
        }
        
        .achievements li {
            margin-bottom: 8px;
            padding-left: 25px;
            position: relative;
            color: #555;
        }
        
        .achievements li:before {
            content: "▶";
            color: #bd3147;
            position: absolute;
            left: 0;
            top: 0;
        }
        
        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }
        
        .stat-card {
            background: linear-gradient(145deg, #304145, #bd3147);
            color: white;
            padding: 25px;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 8px 25px rgba(189, 49, 71, 0.3);
            transition: transform 0.3s;
        }
        
        .stat-card:hover {
            transform: translateY(-8px) scale(1.05);
        }
        
        .stat-number {
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 5px;
        }
        
        .stat-label {
            font-size: 0.9rem;
            opacity: 0.9;
        }
        
        .skills {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }
        
        .skill-category {
            background: linear-gradient(145deg, #f5f7f7, #e8eded);
            padding: 25px;
            border-radius: 12px;
            border-top: 4px solid #bd3147;
        }
        
        .skill-category h3 {
            color: #304145;
            margin-bottom: 15px;
            font-size: 1.2rem;
        }
        
        .skill-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }
        
        .skill-tag {
            background: linear-gradient(145deg, #304145, #bd3147);
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 0.9rem;
            font-weight: 500;
            transition: transform 0.3s;
        }
        
        .skill-tag:hover {
            transform: scale(1.1);
        }
        
        .achievements-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
        }
        
        .achievement-card {
            background: linear-gradient(145deg, #f5f7f7, #e8eded);
            padding: 25px;
            border-radius: 12px;
            border-left: 5px solid #bd3147;
            transition: all 0.3s;
        }
        
        .achievement-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 25px rgba(189, 49, 71, 0.15);
        }
        
        .achievement-year {
            background: linear-gradient(145deg, #304145, #bd3147);
            color: white;
            padding: 5px 12px;
            border-radius: 15px;
            font-size: 0.8rem;
            font-weight: 600;
            display: inline-block;
            margin-bottom: 10px;
        }
        
        .achievement-title {
            color: #333;
            font-weight: 600;
            margin-bottom: 8px;
            font-size: 1.1rem;
        }
        
        .achievement-desc {
            color: #666;
            font-size: 0.95rem;
            line-height: 1.6;
        }
        
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .hero .subtitle {
                font-size: 1.1rem;
            }
            
            .hero .description {
                font-size: 1rem;
            }
            
            .social-links {
                flex-wrap: wrap;
            }
            
            .section {
                padding: 25px;
            }
            
            .section h2 {
                font-size: 1.8rem;
            }
        }
        
        .download-btn {
            background: linear-gradient(145deg, #304145, #bd3147);
            color: white;
            padding: 15px 30px;
            border: none;
            border-radius: 25px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            margin-top: 20px;
        }
        
        .download-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 25px rgba(189, 49, 71, 0.4);
        }
        
        .contact-info {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }
        
        .contact-item {
            display: flex;
            align-items: center;
            gap: 15px;
            padding: 15px;
            background: linear-gradient(145deg, #f5f7f7, #e8eded);
            border-radius: 10px;
        }
        
        .contact-item i {
            color: #bd3147;
            font-size: 1.3rem;
        }
        
        .footer {
            text-align: center;
            color: white;
            margin-top: 50px;
            padding: 30px;
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 15px;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Hero Section -->
        <div class="hero">
            <h1>Gayatri Sathian</h1>
            <div class="subtitle">Strategy & Operations Leader | MBA Candidate</div>
            <div class="description">
                Experienced growth marketing and operations professional with 35+ months of experience driving strategic initiatives, revenue generation, and cross-functional leadership. Currently pursuing MBA at BITSoM (Class of 2026) with a focus on transitioning into HR roles.
            </div>
            <div class="social-links">
                <a href="https://www.linkedin.com/in/gayatri-sathian/" title="LinkedIn" target="_blank">
                    <span class="icon-symbol">💼</span>
                </a>
                <a href="mailto:gayatris.work@gmail.com" title="Email">
                    <span class="icon-symbol">✉️</span>
                </a>
                <a href="https://github.com/gayatri-sathian" title="GitHub" target="_blank">
                    <span class="icon-symbol">💻</span>
                </a>
                <a href="#contact" title="Contact Me">
                    <span class="icon-symbol">📞</span>
                </a>
            </div>
        </div>

        <!-- Key Stats -->
        <div class="section">
            <h2><i class="fas fa-chart-line"></i>Key Achievements & Impact</h2>
            <div class="stats">
                <div class="stat-card">
                    <div class="stat-number">₹2Cr+</div>
                    <div class="stat-label">Monthly Revenue Impact at Zomato</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number">98%</div>
                    <div class="stat-label">Call-to-Meeting Conversion Rate</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number">₹170Cr</div>
                    <div class="stat-label">Working Capital Unlocked (Pernod Ricard)</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number">6800+</div>
                    <div class="stat-label">Vendors Managed & Restructured</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number">25M+</div>
                    <div class="stat-label">Audience Reach (Film Marketing)</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number">1st</div>
                    <div class="stat-label">Rank in BMM (9.2 CGPA)</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number">30%</div>
                    <div class="stat-label">Growth in Social Media Reach</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number">60%</div>
                    <div class="stat-label">Reduction in Manual Follow-ups</div>
                </div>
            </div>
        </div>

        <!-- Experience Section -->
        <div class="section">
            <h2><i class="fas fa-briefcase"></i>Professional Experience</h2>
            
            <div class="experience-item">
                <div class="company">Legalverse</div>
                <div class="role">Head of Growth Marketing</div>
                <div class="duration">Feb 2024 - Apr 2024</div>
                <ul class="achievements">
                    <li>Designed and built 15+ marketing collaterals for 10+ stakeholders, including 2 pitch decks for investors</li>
                    <li>Achieved ~30% growth in social media reach by authoring 20+ thought leadership articles for C-Suite executives</li>
                    <li>Increased employability by ~20% by enabling end-to-end strategic talent acquisition for 5+ cross-functional roles</li>
                </ul>
            </div>

            <div class="experience-item">
                <div class="company">Nova Benefits</div>
                <div class="role">Strategy & Operations Manager (Wellness Team)</div>
                <div class="duration">Apr 2022 - Apr 2023</div>
                <ul class="achievements">
                    <li>Led operations for 4 products: Mental Wellness, Employee Engagement, Gifting, Rewards & Recognition</li>
                    <li>Attracted ~500 participants/session by curating 60+ employee engagement sessions for 30+ companies</li>
                    <li>Generated ~₹12 Lakhs in revenue by closing 3 sales deals (Carl Zeiss & Whizlabs)</li>
                    <li>Achieved 98% call-to-meeting conversion rate (650+ calls) and conducted ~50 wellness sales demos</li>
                    <li>Improved sales efficiency by 12% by leading a sales team of 5 members</li>
                </ul>
            </div>

            <div class="experience-item">
                <div class="company">Zomato</div>
                <div class="role">Account Manager</div>
                <div class="duration">Mar 2021 - Apr 2022</div>
                <ul class="achievements">
                    <li>Spearheaded delivery & dine-in operations for top 140 restaurants in high-growth localities (Mumbai)</li>
                    <li>Facilitated incremental topline growth worth ~₹2 Crore/month & locked-in Ad-Sales worth ~₹8 Lakhs/month</li>
                    <li>Secured Zomato Pro supply for 250+ restaurants, overseeing upselling, cross-selling, and renewals</li>
                    <li>Boosted menu-to-cart (M2C) & cart-to-order (C2O) rates by ~25% by optimizing menus for 300+ restaurants</li>
                </ul>
            </div>

            <div class="experience-item">
                <div class="company">PVR Pictures</div>
                <div class="role">Marketing Executive</div>
                <div class="duration">Aug 2020 - Feb 2021</div>
                <ul class="achievements">
                    <li>Developed marketing plans for 30+ global, award-winning films like Minari, Our Father, The Secret</li>
                    <li>Enhanced reach to ~25Mn by partnering with 50+ brands for integrated omnichannel marketing</li>
                    <li>Attained ~20% increase in followers & engagement by supervising digital team operations</li>
                    <li>Engaged ~1Mn customers by managing CRM (65+ emailers and 70+ push notifications)</li>
                </ul>
            </div>
        </div>

        <!-- Education Section -->
        <div class="section">
            <h2><i class="fas fa-graduation-cap"></i>Education</h2>
            
            <div class="education-item">
                <div class="company">BITSoM - BITS School of Management</div>
                <div class="role">MBA Candidate</div>
                <div class="duration">Class of 2026</div>
                <ul class="achievements">
                    <li>Currently pursuing MBA with focus on HR transition</li>
                    <li>Active in student organizations and leadership roles</li>
                </ul>
            </div>

            <div class="education-item">
                <div class="company">Mithibai College, Mumbai</div>
                <div class="role">Bachelor of Mass Media (BMM)</div>
                <div class="duration">2020</div>
                <ul class="achievements">
                    <li>CGPA: 9.2 - Ranked 1st out of 60 students</li>
                    <li>Specialized in media studies and communications</li>
                </ul>
            </div>
        </div>

        <!-- Key Internships -->
        <div class="section">
            <h2><i class="fas fa-user-tie"></i>Key Internships</h2>
            
            <div class="internship-item">
                <div class="company">Pernod Ricard India</div>
                <div class="role">Marketing Procurement Intern</div>
                <div class="duration">April 2025 - June 2025</div>
                <ul class="achievements">
                    <li>Restructured credit payment cycles for 6,800+ vendors, unlocking ~₹170 Cr in working capital</li>
                    <li>Automated tracking of 25+ contracts via Power Automate, reducing manual follow-ups by ~60%</li>
                    <li>Created 7 data-driven SLA-linked vendor scorecards with 100+ KPIs</li>
                </ul>
            </div>

            <div class="internship-item">
                <div class="company">Hindustan Unilever (HUL)</div>
                <div class="role">Marketing Intern & Communication Strategy Intern</div>
                <div class="duration">Apr 2019 - Mar 2020</div>
                <ul class="achievements">
                    <li>Assisted in launch of 2 Surf Excel products across 8+ states</li>
                    <li>Planned & executed annual leadership event with 100+ C-suite leaders</li>
                    <li>Developed 25+ creatives for activation kits and internal branding</li>
                </ul>
            </div>
        </div>

        <!-- Skills Section -->
        <div class="section">
            <h2><i class="fas fa-cogs"></i>Skills & Expertise</h2>
            <div class="skills">
                <div class="skill-category">
                    <h3>CRM & Analytics</h3>
                    <div class="skill-tags">
                        <div class="skill-tag">Zoho</div>
                        <div class="skill-tag">Capillary</div>
                        <div class="skill-tag">Netcore</div>
                        <div class="skill-tag">Nielsen</div>
                        <div class="skill-tag">Power Automate</div>
                    </div>
                </div>
                <div class="skill-category">
                    <h3>Marketing & Growth</h3>
                    <div class="skill-tags">
                        <div class="skill-tag">Growth Marketing</div>
                        <div class="skill-tag">Digital Marketing</div>
                        <div class="skill-tag">Content Strategy</div>
                        <div class="skill-tag">Brand Partnerships</div>
                        <div class="skill-tag">Campaign Management</div>
                    </div>
                </div>
                <div class="skill-category">
                    <h3>Operations & Strategy</h3>
                    <div class="skill-tags">
                        <div class="skill-tag">Strategic Planning</div>
                        <div class="skill-tag">Process Optimization</div>
                        <div class="skill-tag">Vendor Management</div>
                        <div class="skill-tag">Sales Operations</div>
                        <div class="skill-tag">Team Leadership</div>
                    </div>
                </div>
                <div class="skill-category">
                    <h3>Specialized Skills</h3>
                    <div class="skill-tags">
                        <div class="skill-tag">Certified Yoga Instructor</div>
                        <div class="skill-tag">Research & Writing</div>
                        <div class="skill-tag">Project Management</div>
                        <div class="skill-tag">Data Analysis</div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Achievements Section -->
        <div class="section">
            <h2><i class="fas fa-trophy"></i>Awards & Achievements</h2>
            <div class="achievements-grid">
                <div class="achievement-card">
                    <div class="achievement-year">2024</div>
                    <div class="achievement-title">Inside IIM Award</div>
                    <div class="achievement-desc">Awarded title of India's Most Promising Incoming MBA Student 2024 (1/50 out of ~1066 nominees)</div>
                </div>
                <div class="achievement-card">
                    <div class="achievement-year">2024</div>
                    <div class="achievement-title">Conference Management</div>
                    <div class="achievement-desc">Managed ₹5L+ budget for USC BITSoM conference, achieving ~15% cost savings</div>
                </div>
                <div class="achievement-card">
                    <div class="achievement-year">2023</div>
                    <div class="achievement-title">Volunteering Impact</div>
                    <div class="achievement-desc">Mentored 20+ underprivileged children from Mathura as part of Freedom Employability Academy</div>
                </div>
                <div class="achievement-card">
                    <div class="achievement-year">2019</div>
                    <div class="achievement-title">Published Writer</div>
                    <div class="achievement-desc">Authored and published article "Educated and Unemployed? Get in Line" in The Wire</div>
                </div>
                <div class="achievement-card">
                    <div class="achievement-year">2019</div>
                    <div class="achievement-title">Research Presentation</div>
                    <div class="achievement-desc">Presented research paper on "Lack of representation of women due to perceived gender roles"</div>
                </div>
                <div class="achievement-card">
                    <div class="achievement-year">2015</div>
                    <div class="achievement-title">Yoga Certification</div>
                    <div class="achievement-desc">Certified Yoga Instructor from The Yoga Institute, Mumbai (200-hour Traditional Yoga course)</div>
                </div>
            </div>
        </div>

        <!-- Contact Section -->
        <div class="section">
            <h2><i class="fas fa-envelope"></i>Get In Touch</h2>
            <p>I'm always open to discussing new opportunities, collaborations, or just connecting with fellow professionals. Feel free to reach out!</p>
            
            <div class="contact-info">
                <div class="contact-item">
                    <i class="fas fa-envelope"></i>
                    <div>gayatris.work@gmail.com</div>
                </div>
                <div class="contact-item">
                    <i class="fab fa-linkedin"></i>
                    <div>linkedin.com/in/gayatri-sathian</div>
                </div>
            </div>
            
            <button class="download-btn" onclick="downloadCV()">
                <i class="fas fa-download"></i>
                Download CV
            </button>
        </div>

        <div class="footer">
            <p>&copy; 2024 Gayatri Sathian. All rights reserved. | Designed with passion for excellence.</p>
        </div>
    </div>

    <script>
        // Add smooth scrolling for navigation
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Add animation on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver(function(entries) {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        // Observe all sections
        document.querySelectorAll('.section').forEach(section => {
            section.style.opacity = '0';
            section.style.transform = 'translateY(30px)';
            section.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            observer.observe(section);
        });

        // Download CV function
        function downloadCV() {
            // This would typically link to your actual CV file
            alert('CV download functionality would be implemented here. Please upload your CV file to your GitHub repository and update this link.');
            // window.open('path-to-your-cv.pdf', '_blank');
        }

        // Add typing effect to the hero title
        const title = document.querySelector('.hero h1');
        const text = title.textContent;
        title.textContent = '';
        let i = 0;

        function typeWriter() {
            if (i < text.length) {
                title.textContent += text.charAt(i);
                i++;
                setTimeout(typeWriter, 100);
            }
        }

        // Start typing effect after a short delay
        setTimeout(typeWriter, 500);

        // Add hover effects for stat cards
        document.querySelectorAll('.stat-card').forEach(card => {
            card.addEventListener('mouseenter', function() {
                this.style.transform = 'translateY(-8px) scale(1.05)';
            });
            
            card.addEventListener('mouseleave', function() {
                this.style.transform = 'translateY(0) scale(1)';
            });
        });

        // Add click effects for skill tags
        document.querySelectorAll('.skill-tag').forEach(tag => {
            tag.addEventListener('click', function() {
                this.style.animation = 'pulse 0.6s';
                setTimeout(() => {
                    this.style.animation = '';
                }, 600);
            });
        });

        // Add CSS animation for pulse effect
        const style = document.createElement('style');
        style.textContent = `
            @keyframes pulse {
                0% { transform: scale(1); }
                50% { transform: scale(1.1); }
                100% { transform: scale(1); }
            }
        `;
        document.head.appendChild(style);
    </script>
</body>
</html>
