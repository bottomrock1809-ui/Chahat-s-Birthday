<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Love - Chahat ❤️</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <div class="floating-photos-container" id="floatingPhotosContainer"></div>
        <div class="content-wrapper">
            <div class="countdown-section" id="countdownSection">
                <h1 class="title">Something Special is Coming...</h1>
                <p class="subtitle">For My Love, Chahat ❤️</p>
                <div class="countdown-timer">
                    <div class="time-unit">
                        <span class="time-value" id="days">00</span>
                        <span class="time-label">Days</span>
                    </div>
                    <span class="separator">:</span>
                    <div class="time-unit">
                        <span class="time-value" id="hours">00</span>
                        <span class="time-label">Hours</span>
                    </div>
                    <span class="separator">:</span>
                    <div class="time-unit">
                        <span class="time-value" id="minutes">00</span>
                        <span class="time-label">Minutes</span>
                    </div>
                    <span class="separator">:</span>
                    <div class="time-unit">
                        <span class="time-value" id="seconds">00</span>
                        <span class="time-label">Seconds</span>
                    </div>
                </div>
                <p class="birthday-text">Your Birthday is coming, and I have something to ask you... 💍</p>
                <div class="quote-section">
                    <p class="romantic-quote" id="randomQuote"></p>
                </div>
                <button class="btn-skip" onclick="skipCountdown()">Skip Countdown</button>
            </div>

            <div class="proposal-section hidden" id="proposalSection">
                <div class="proposal-card">
                    <h1 class="proposal-title">Chahat ❤️</h1>
                    <div class="proposal-message">
                        <p>From the moment I met you, my life changed completely.</p>
                        <p>You bring joy, love, and light to every single day of my life.</p>
                        <p>Your smile makes my heart skip a beat.</p>
                        <p>You are my best friend, my love, my everything.</p>
                        <p class="quote-in-proposal">"Every moment with you feels like a beautiful dream I never want to wake up from."</p>
                        <p>On your special day, I want to ask you the most important question...</p>
                        <p class="big-question">Will you marry me? 💍</p>
                    </div>
                    <div class="proposal-buttons">
                        <button class="btn yes-btn" onclick="handleYes()">YES! 💕</button>
                        <button class="btn maybe-btn" onclick="handleMaybe()">MAYBE 😊</button>
                    </div>
                </div>
            </div>

            <div class="acceptance-section hidden" id="acceptanceSection">
                <div class="celebration">
                    <h1 class="acceptance-title">SHE SAID YES! 💍✨</h1>
                    <div class="photo-reveal">
                        <img id="mainPhoto" src="https://images.unsplash.com/photo-1544078751-58fee2d8a03b?w=500&h=600&fit=crop" alt="Our Beautiful Moment" class="main-photo">
                    </div>
                    <p class="acceptance-quote">I promise to love you forever, through every moment, every dream, and every adventure. You are my greatest blessing.</p>
                    <p class="message">
                        I love you so much, Chahat!<br>
                        Let's create beautiful memories together forever! 💕<br>
                        <span class="name-highlight">- Your Ayush ❤️</span>
                    </p>
                    <div class="hearts-celebration" id="heartsCelebration"></div>
                    <div class="confetti" id="confetti"></div>
                </div>
            </div>

            <div class="maybe-section hidden" id="maybeSection">
                <div class="maybe-card">
                    <h1>I'll Wait For You 💕</h1>
                    <p class="maybe-quote">True love doesn't give up, it waits patiently. You are worth forever to me.</p>
                    <p>Take your time, my love. I'm patient and willing to wait forever for you.</p>
                    <p class="sub-msg">You mean everything to me, and our love is worth waiting for...</p>
                    <p>No matter what, I'm here for you always. 💕</p>
                    <button class="btn retry-btn" onclick="backToProposal()">Ask Again</button>
                </div>
            </div>
        </div>
    </div>
    <script src="script.js"></script>
</body>
</html>
