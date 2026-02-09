<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Heart's Question for You, Dorine</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #f9d1d1, #ffebee);
            color: #5a3d5c;
            overflow-x: hidden;
            line-height: 1.6;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        
        /* Header Styles */
        header {
            text-align: center;
            padding: 40px 20px;
            background: rgba(255, 255, 255, 0.85);
            border-radius: 20px;
            margin: 20px 0;
            box-shadow: 0 10px 30px rgba(186, 104, 200, 0.2);
        }
        
        h1 {
            font-family: 'Dancing Script', cursive;
            font-size: 4.5rem;
            color: #d32f75;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
        }
        
        .subtitle {
            font-size: 1.5rem;
            color: #8e5a9b;
            margin-bottom: 20px;
        }
        
        .names {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 20px;
            margin: 30px 0;
            flex-wrap: wrap;
        }
        
        .name-box {
            padding: 15px 30px;
            border-radius: 50px;
            font-size: 1.8rem;
            font-weight: 600;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        
        .akaal {
            background: linear-gradient(to right, #ff7eb3, #ff758c);
            color: white;
        }
        
        .heart {
            font-size: 3rem;
            color: #ff4081;
            animation: heartbeat 1.5s infinite;
        }
        
        .dorine {
            background: linear-gradient(to right, #a18cd1, #fbc2eb);
            color: white;
        }
        
        @keyframes heartbeat {
            0% { transform: scale(1); }
            5% { transform: scale(1.2); }
            10% { transform: scale(1.1); }
            15% { transform: scale(1.25); }
            50% { transform: scale(1); }
            100% { transform: scale(1); }
        }
        
        /* Section Styles */
        .section {
            background: rgba(255, 255, 255, 0.9);
            border-radius: 20px;
            padding: 40px;
            margin: 30px 0;
            box-shadow: 0 10px 30px rgba(186, 104, 200, 0.15);
            transition: transform 0.3s ease;
        }
        
        .section:hover {
            transform: translateY(-5px);
        }
        
        .section-title {
            font-family: 'Dancing Script', cursive;
            font-size: 3rem;
            color: #d32f75;
            margin-bottom: 20px;
            text-align: center;
        }
        
        .section-content {
            font-size: 1.2rem;
            line-height: 1.8;
            color: #5a3d5c;
        }
        
        /* Photo Gallery */
        .photo-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }
        
        .photo-placeholder {
            height: 200px;
            background: linear-gradient(45deg, #fbc2eb, #a6c1ee);
            border-radius: 15px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: white;
            font-size: 4rem;
            transition: transform 0.3s ease;
        }
        
        .photo-placeholder:hover {
            transform: scale(1.05);
        }
        
        .photo-placeholder span {
            font-size: 1rem;
            margin-top: 10px;
        }
        
        /* Timeline */
        .timeline {
            position: relative;
            max-width: 800px;
            margin: 40px auto;
        }
        
        .timeline-item {
            padding: 20px 30px;
            background: white;
            border-radius: 15px;
            margin-bottom: 30px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            position: relative;
            border-left: 5px solid #ff4081;
        }
        
        .timeline-date {
            font-weight: 600;
            color: #ff4081;
            margin-bottom: 10px;
        }
        
        /* Proposal Section */
        #proposal {
            text-align: center;
            background: linear-gradient(135deg, #ffebee, #fce4ec);
            position: relative;
            overflow: hidden;
        }
        
        .proposal-content {
            position: relative;
            z-index: 2;
        }
        
        .ring {
            font-size: 5rem;
            color: gold;
            margin: 20px 0;
            animation: spin 10s linear infinite;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        .proposal-question {
            font-family: 'Dancing Script', cursive;
            font-size: 3.5rem;
            color: #d32f75;
            margin: 30px 0;
            line-height: 1.3;
        }
        
        .buttons {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin-top: 40px;
            flex-wrap: wrap;
        }
        
        .btn {
            padding: 18px 40px;
            font-size: 1.5rem;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .yes-btn {
            background: linear-gradient(to right, #4CAF50, #8BC34A);
            color: white;
            box-shadow: 0 10px 20px rgba(76, 175, 80, 0.3);
        }
        
        .yes-btn:hover {
            transform: scale(1.1);
            box-shadow: 0 15px 25px rgba(76, 175, 80, 0.4);
        }
        
        .no-btn {
            background: linear-gradient(to right, #f44336, #FF9800);
            color: white;
            box-shadow: 0 10px 20px rgba(244, 67, 54, 0.3);
        }
        
        .no-btn:hover {
            transform: scale(1.05);
        }
        
        /* Memories Section */
        .memories-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 30px;
        }
        
        .memory {
            background: white;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
        }
        
        .memory-title {
            color: #d32f75;
            font-size: 1.5rem;
            margin-bottom: 10px;
        }
        
        /* Footer */
        footer {
            text-align: center;
            padding: 30px;
            margin-top: 40px;
            color: #8e5a9b;
            font-size: 1.1rem;
            background: rgba(255, 255, 255, 0.85);
            border-radius: 20px;
        }
        
        .signature {
            font-family: 'Dancing Script', cursive;
            font-size: 2.5rem;
            color: #d32f75;
            margin-top: 10px;
        }
        
        /* Floating Elements */
        .floating-heart {
            position: fixed;
            font-size: 2rem;
            color: rgba(255, 64, 129, 0.3);
            z-index: -1;
            animation: float 15s infinite linear;
        }
        
        @keyframes float {
            0% { transform: translateY(0) rotate(0deg); opacity: 0.7; }
            100% { transform: translateY(-100vh) rotate(360deg); opacity: 0; }
        }
        
        /* Responsive Design */
        @media (max-width: 768px) {
            h1 { font-size: 3rem; }
            .section-title { font-size: 2.5rem; }
            .proposal-question { font-size: 2.5rem; }
            .btn { padding: 15px 30px; font-size: 1.3rem; }
            .names { flex-direction: column; }
            .section { padding: 30px 20px; }
        }
        
        /* Confetti */
        .confetti {
            position: fixed;
            width: 15px;
            height: 15px;
            background-color: #f00;
            top: 0;
            opacity: 0;
            z-index: 1000;
        }
    </style>
</head>
<body>
    <!-- Floating hearts -->
    <div id="floating-hearts"></div>
    
    <!-- Confetti container -->
    <div id="confetti-container"></div>
    
    <div class="container">
        <!-- Header -->
        <header>
            <h1>My Dearest Dorine</h1>
            <p class="subtitle">This Valentine's Day, I have a very special question for you</p>
            
            <div class="names">
                <div class="name-box akaal">Akaal Jonathan</div>
                <div class="heart"><i class="fas fa-heart"></i></div>
                <div class="name-box dorine">Dorine Imana</div>
            </div>
            
            <p class="subtitle">A journey of love that leads to this moment</p>
        </header>
        
        <!-- My Feelings Section -->
        <section class="section" id="feelings">
            <h2 class="section-title">My Heart's Truth</h2>
            <div class="section-content">
                <p>My dearest Dorine,</p>
                <p>From the moment you came into my life, everything changed. You brought with you a light that brightened my darkest days and a warmth that filled the coldest spaces in my heart.</p>
                <p>For so long, I've cherished you, admired you, and loved you more with each passing day. Your smile is my sunrise, your laughter my favorite melody, and your presence my greatest comfort.</p>
                <p>They say love is patient, and love is kind. In all my patience, I've waited for this moment—the moment when I can finally ask you to be my forever.</p>
                <p>This Valentine's Day, I want to make it unforgettable by giving you my heart completely.</p>
            </div>
        </section>
        
        <!-- Our Memories Section -->
        <section class="section" id="memories">
            <h2 class="section-title">Our Beautiful Memories</h2>
            <div class="memories-container">
                <div class="memory">
                    <h3 class="memory-title">The First Time We Met</h3>
                    <p>I still remember how the room seemed to light up when you walked in. Your confidence, your smile, your energy—it captivated me instantly.</p>
                </div>
                <div class="memory">
                    <h3 class="memory-title">Our First Conversation</h3>
                    <p>We talked for hours about everything and nothing. I knew then that I had found someone truly special.</p>
                </div>
                <div class="memory">
                    <h3 class="memory-title">The Little Moments</h3>
                    <p>From shared laughs over coffee to quiet moments of understanding, every second with you has been a treasure.</p>
                </div>
            </div>
            
            <!-- Photo Gallery Placeholder -->
            <div class="photo-grid">
                <div class="photo-placeholder">
                    <i class="fas fa-camera"></i>
                    <span>Our first photo together</span>
                </div>
                <div class="photo-placeholder">
                    <i class="fas fa-heart"></i>
                    <span>That special day</span>
                </div>
                <div class="photo-placeholder">
                    <i class="fas fa-smile"></i>
                    <span>Your beautiful smile</span>
                </div>
                <div class="photo-placeholder">
                    <i class="fas fa-star"></i>
                    <span>My favorite memory</span>
                </div>
            </div>
        </section>
        
        <!-- Timeline of Our Love -->
        <section class="section" id="timeline">
            <h2 class="section-title">Our Journey</h2>
            <div class="timeline">
                <div class="timeline-item">
                    <div class="timeline-date">The Beginning</div>
                    <p>The day I realized I was falling in love with you. Your kindness and grace touched my soul in ways I never thought possible.</p>
                </div>
                <div class="timeline-item">
                    <div class="timeline-date">Growing Closer</div>
                    <p>With each shared secret, each inside joke, each moment of vulnerability, our connection deepened into something beautiful and rare.</p>
                </div>
                <div class="timeline-item">
                    <div class="timeline-date">The Realization</div>
                    <p>I knew without a doubt that you were the one I wanted to spend my life with. My love for you had grown into a certainty.</p>
                </div>
                <div class="timeline-item">
                    <div class="timeline-date">Today</div>
                    <p>This Valentine's Day, I'm ready to take the most important step of my life with you by my side.</p>
                </div>
            </div>
        </section>
        
        <!-- The Proposal -->
        <section class="section" id="proposal">
            <div class="proposal-content">
                <h2 class="section-title">The Question</h2>
                
                <div class="ring">
                    <i class="fas fa-gem"></i>
                </div>
                
                <p class="section-content">
                    Dorine Imana, you are the most amazing person I have ever known.<br>
                    You've made me happier than I ever thought possible.<br>
                    You've shown me what true love really means.
                </p>
                
                <div class="proposal-question">
                    Will you make me the happiest man alive<br>
                    and be my Valentine forever?
                </div>
                
                <div class="buttons">
                    <button class="btn yes-btn" id="yesBtn">
                        <i class="fas fa-heart"></i> YES, A THOUSAND TIMES YES!
                    </button>
                    <button class="btn no-btn" id="noBtn">
                        <i class="fas fa-times"></i> No
                    </button>
                </div>
                
                <p class="section-content" style="margin-top: 40px; font-style: italic;">
                    My love for you is eternal, boundless, and true.<br>
                    I promise to cherish you, honor you, and love you every day of my life.
                </p>
            </div>
        </section>
        
        <!-- Footer -->
        <footer>
            <p>With all my love, now and forever</p>
            <div class="signature">Akaal Jonathan</div>
            <p style="margin-top: 20px;">This Valentine's Day and every day that follows</p>
        </footer>
    </div>

    <script>
        // Create floating hearts
        function createFloatingHearts() {
            const container = document.getElementById('floating-hearts');
            const heartCount = 50;
            
            for (let i = 0; i < heartCount; i++) {
                const heart = document.createElement('div');
                heart.className = 'floating-heart';
                heart.innerHTML = '<i class="fas fa-heart"></i>';
                
                // Random properties
                const size = Math.random() * 30 + 10;
                const left = Math.random() * 100;
                const delay = Math.random() * 15;
                const duration = Math.random() * 20 + 10;
                
                heart.style.fontSize = `${size}px`;
                heart.style.left = `${left}vw`;
                heart.style.animationDelay = `${delay}s`;
                heart.style.animationDuration = `${duration}s`;
                
                container.appendChild(heart);
            }
        }
        
        // Create confetti
        function createConfetti() {
            const container = document.getElementById('confetti-container');
            const colors = ['#ff4081', '#d32f75', '#ff7eb3', '#a18cd1', '#4CAF50'];
            const confettiCount = 200;
            
            for (let i = 0; i < confettiCount; i++) {
                const confetti = document.createElement('div');
                confetti.className = 'confetti';
                
                // Random properties
                const color = colors[Math.floor(Math.random() * colors.length)];
                const size = Math.random() * 15 + 5;
                const left = Math.random() * 100;
                const delay = Math.random() * 5;
                const duration = Math.random() * 3 + 2;
                
                confetti.style.backgroundColor = color;
                confetti.style.width = `${size}px`;
                confetti.style.height = `${size}px`;
                confetti.style.left = `${left}vw`;
                confetti.style.animationDelay = `${delay}s`;
                confetti.style.animationDuration = `${duration}s`;
                
                // Random shape
                if (Math.random() > 0.5) {
                    confetti.style.borderRadius = '50%';
                }
                
                container.appendChild(confetti);
            }
            
            // Animate confetti
            setTimeout(() => {
                const confettiElements = document.querySelectorAll('.confetti');
                confettiElements.forEach(el => {
                    el.style.opacity = '1';
                    el.style.top = '100vh';
                    el.style.transform = `rotate(${Math.random() * 720}deg)`;
                });
            }, 100);
            
            // Remove confetti after animation
            setTimeout(() => {
                const confettiElements = document.querySelectorAll('.confetti');
                confettiElements.forEach(el => {
                    el.remove();
                });
            }, 5000);
        }
        
        // Handle the Yes button click
        document.getElementById('yesBtn').addEventListener('click', function() {
            createConfetti();
            
            // Change the proposal text
            const proposalQuestion = document.querySelector('.proposal-question');
            proposalQuestion.innerHTML = "You've made me the happiest man in the world!<br>I love you, Dorine!";
            
            // Change the buttons
            const buttonsDiv = document.querySelector('.buttons');
            buttonsDiv.innerHTML = `
                <div style="font-size: 2rem; color: #4CAF50; font-weight: bold;">
                    <i class="fas fa-heart"></i> SHE SAID YES! <i class="fas fa-heart"></i>
                </div>
                <p style="margin-top: 20px; font-size: 1.5rem; color: #d32f75;">
                    Forever starts now, my love!
                </p>
            `;
            
            // Play a romantic sound (in a real site, you would have an actual sound file)
            const audio = new Audio('https://assets.mixkit.co/sfx/preview/mixkit-romantic-heartbeat-1155.mp3');
            audio.play().catch(e => console.log("Audio play failed:", e));
            
            // Scroll to proposal section
            document.getElementById('proposal').scrollIntoView({ behavior: 'smooth' });
        });
        
        // Handle the No button (with some fun)
        document.getElementById('noBtn').addEventListener('click', function() {
            // Move the No button randomly
            const noBtn = document.getElementById('noBtn');
            const maxX = window.innerWidth - noBtn.offsetWidth;
            const maxY = window.innerHeight - noBtn.offsetHeight;
            
            const randomX = Math.random() * maxX;
            const randomY = Math.random() * maxY;
            
            noBtn.style.position = 'fixed';
            noBtn.style.left = `${randomX}px`;
            noBtn.style.top = `${randomY}px`;
            
            // Change the text on the No button sometimes
            const messages = [
                "Are you sure?",
                "Think again!",
                "Really?",
                "My heart!",
                "Please?",
                "Give me a chance!",
                "I'll love you forever!",
                "Try again!"
            ];
            
            const randomMessage = messages[Math.floor(Math.random() * messages.length)];
            noBtn.innerHTML = `<i class="fas fa-times"></i> ${randomMessage}`;
            
            // Make the Yes button bigger
            const yesBtn = document.getElementById('yesBtn');
            yesBtn.style.transform = 'scale(1.2)';
            setTimeout(() => {
                yesBtn.style.transform = 'scale(1.1)';
            }, 300);
        });
        
        // Initialize floating hearts when page loads
        window.addEventListener('load', function() {
            createFloatingHearts();
            
            // Add a romantic message in the console
            console.log("%cDear Dorine,%c\n\nThis website was created with all the love in my heart.\nEvery line of code represents my feelings for you.\n\nWith eternal love,\nAkaal Jonathan", 
                "color: #d32f75; font-size: 18px; font-weight: bold;", 
                "color: #5a3d5c; font-size: 14px;");
        });
        
        // Add scroll effect to sections
        window.addEventListener('scroll', function() {
            const sections = document.querySelectorAll('.section');
            const windowHeight = window.innerHeight;
            
            sections.forEach(section => {
                const sectionTop = section.getBoundingClientRect().top;
                if (sectionTop < windowHeight * 0.75) {
                    section.style.opacity = '1';
                    section.style.transform = 'translateY(0)';
                }
            });
        });
        
        // Initialize section opacity
        document.querySelectorAll('.section').forEach(section => {
            section.style.opacity = '0.8';
            section.style.transition = 'opacity 0.8s ease, transform 0.8s ease';
        });
    </script>
</body>
</html>
