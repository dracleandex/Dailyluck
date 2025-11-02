<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Daily Luck Score - Farcaster Mini App</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @keyframes spin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        .animate-spin {
            animation: spin 1s linear infinite;
        }
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }
        .animate-pulse {
            animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
        }
    </style>
</head>
<body>
    <div id="app">
        <div class="min-h-screen bg-gradient-to-br from-purple-900 via-blue-900 to-indigo-900 flex items-center justify-center">
            <div class="text-white text-xl animate-pulse">Loading your luck...</div>
        </div>
    </div>

    <script type="module">
        // Import Farcaster SDK
        let sdk = null;
        try {
            const module = await import('https://esm.sh/@farcaster/frame-sdk@0.1.0');
            sdk = module.sdk;
            await sdk.actions.ready();
        } catch (e) {
            console.log('SDK not available - running in preview mode');
        }

        class DailyLuckApp {
            constructor() {
                this.hasRolled = false;
                this.isRolling = false;
                this.score = 0;
                this.displayScore = 0;
                this.userName = '';
                this.leaderboard = [];
                this.loading = true;
                this.error = null;
                this.init();
            }

            getTodayKey() {
                const today = new Date();
                return `${today.getFullYear()}-${String(today.getMonth() + 1).padStart(2, '0')}-${String(today.getDate()).padStart(2, '0')}`;
            }

            async init() {
                try {
                    // Get user context from Farcaster
                    if (sdk) {
                        try {
                            const context = await sdk.context;
                            this.userName = context.user?.username || context.user?.fid?.toString() || this.generateUsername();
                        } catch (e) {
                            console.log('Context error:', e);
                            this.userName = this.generateUsername();
                        }
                    } else {
                        this.userName = this.generateUsername();
                    }

                    // Check if user already rolled today
                    await this.checkTodayScore();
                    
                    // Load leaderboard
                    await this.loadLeaderboard();
                    
                    this.loading = false;
                    this.render();
                } catch (err) {
                    console.error('Init error:', err);
                    this.error = 'Failed to load. Please refresh the page.';
                    this.loading = false;
                    this.render();
                }
            }

            generateUsername() {
                return 'user_' + Math.floor(Math.random() * 100000);
            }

            async checkTodayScore() {
                try {
                    const todayKey = this.getTodayKey();
                    const userScoreKey = `score:${todayKey}:${this.userName}`;
                    
                    const result = await window.storage.get(userScoreKey, true);
                    if (result && result.value) {
                        this.score = parseInt(result.value);
                        this.displayScore = this.score;
                        this.hasRolled = true;
                    }
                } catch (e) {
                    // User hasn't rolled today - this is expected
                    console.log('No score found for today');
                }
            }

            async loadLeaderboard() {
                try {
                    const todayKey = this.getTodayKey();
                    const listResult = await window.storage.list(`score:${todayKey}:`, true);
                    
                    if (listResult && listResult.keys && listResult.keys.length > 0) {
                        const scores = [];
                        
                        for (const key of listResult.keys) {
                            try {
                                const result = await window.storage.get(key, true);
                                if (result && result.value) {
                                    const parts = key.split(':');
                                    const username = parts[2] || 'anonymous';
                                    scores.push({
                                        username: username,
                                        score: parseInt(result.value)
                                    });
                                }
                            } catch (e) {
                                console.error('Error loading individual score:', e);
                            }
                        }
                        
                        // Sort by score descending
                        scores.sort((a, b) => b.score - a.score);
                        this.leaderboard = scores.slice(0, 10);
                    }
                } catch (err) {
                    console.error('Leaderboard error:', err);
                    // Non-critical error, continue without leaderboard
                }
            }

            async rollDice() {
                if (this.hasRolled || this.isRolling) return;

                this.isRolling = true;
                this.error = null;
                this.render();

                // Generate final score
                const finalScore = Math.floor(Math.random() * 100) + 1;

                // Animate the counting
                let current = 0;
                const steps = 25;
                const duration = 2000; // 2 seconds
                const stepDuration = duration / steps;

                const animateScore = () => {
                    if (current < finalScore) {
                        current = Math.min(current + Math.ceil((finalScore - current) / 5) + Math.floor(Math.random() * 3), finalScore);
                        this.displayScore = current;
                        this.render();
                        setTimeout(animateScore, stepDuration);
                    } else {
                        this.displayScore = finalScore;
                        this.score = finalScore;
                        this.isRolling = false;
                        this.hasRolled = true;
                        this.render();
                        this.saveScore(finalScore);
                    }
                };

                setTimeout(animateScore, 100);
            }

            async saveScore(finalScore) {
                try {
                    const todayKey = this.getTodayKey();
                    const userScoreKey = `score:${todayKey}:${this.userName}`;
                    
                    await window.storage.set(userScoreKey, finalScore.toString(), true);
                    
                    // Reload leaderboard
                    await this.loadLeaderboard();
                    this.render();
                } catch (err) {
                    console.error('Save error:', err);
                    this.error = 'Score saved locally but not to leaderboard';
                    this.render();
                }
            }

            getLuckMessage(score) {
                if (score >= 95) return { text: "🌟 LEGENDARY LUCK!", color: "text-yellow-300", emoji: "🎆" };
                if (score >= 85) return { text: "✨ AMAZING LUCK!", color: "text-yellow-300", emoji: "⭐" };
                if (score >= 70) return { text: "🍀 Super Lucky!", color: "text-green-300", emoji: "🎉" };
                if (score >= 55) return { text: "😊 Pretty Lucky!", color: "text-blue-300", emoji: "👍" };
                if (score >= 40) return { text: "🎲 Average Luck", color: "text-gray-300", emoji: "😐" };
                if (score >= 25) return { text: "📉 Below Average", color: "text-orange-300", emoji: "😕" };
                return { text: "😅 Better Luck Tomorrow!", color: "text-red-300", emoji: "🌧️" };
            }

            getMedalEmoji(index) {
                if (index === 0) return '🥇';
                if (index === 1) return '🥈';
                if (index === 2) return '🥉';
                return `${index + 1}.`;
            }

            async shareScore() {
                const text = `🎲 I got a luck score of ${this.score}/100 today!\n\n✨ Check your daily luck too!`;
                
                if (sdk && sdk.actions) {
                    try {
                        await sdk.actions.openUrl(`https://warpcast.com/~/compose?text=${encodeURIComponent(text)}`);
                    } catch (e) {
                        console.error('Share error:', e);
                    }
                } else {
                    // Fallback for testing
                    alert('Share: ' + text);
                }
            }

            render() {
                const app = document.getElementById('app');
                
                if (this.loading) {
                    app.innerHTML = `
                        <div class="min-h-screen bg-gradient-to-br from-purple-900 via-blue-900 to-indigo-900 flex items-center justify-center">
                            <div class="text-white text-xl animate-pulse">Loading your luck...</div>
                        </div>
                    `;
                    return;
                }

                const luckMsg = this.getLuckMessage(this.displayScore);
                
                app.innerHTML = `
                    <div class="min-h-screen bg-gradient-to-br from-purple-900 via-blue-900 to-indigo-900 p-4">
                        <div class="max-w-2xl mx-auto py-6">
                            
                            <!-- Header -->
                            <div class="text-center mb-8">
                                <div class="flex items-center justify-center gap-3 mb-3">
                                    <span class="text-5xl">✨</span>
                                    <h1 class="text-5xl font-bold text-white">Daily Luck</h1>
                                    <span class="text-5xl">✨</span>
                                </div>
                                <p class="text-blue-200 text-lg">Test your luck once per day!</p>
                            </div>

                            <!-- Main Card -->
                            <div class="bg-white/10 backdrop-blur-lg rounded-3xl p-8 mb-6 border border-white/20 shadow-2xl">
                                ${!this.hasRolled ? `
                                    <div class="text-center">
                                        <div class="mb-8">
                                            <div class="text-8xl mb-6 ${this.isRolling ? 'animate-spin' : ''}">🎲</div>
                                            ${this.isRolling ? `
                                                <div class="text-6xl font-bold text-white mb-4">${this.displayScore}</div>
                                                <p class="text-blue-200 text-xl animate-pulse">Rolling...</p>
                                            ` : `
                                                <p class="text-white text-2xl mb-3 font-semibold">Ready to test your luck?</p>
                                                <p class="text-blue-200 text-lg">Click the button to reveal your luck score!</p>
                                            `}
                                        </div>
                                        
                                        ${!this.isRolling ? `
                                            <button
                                                onclick="window.luckApp.rollDice()"
                                                class="w-full py-6 rounded-2xl font-bold text-2xl transition-all transform bg-gradient-to-r from-pink-500 to-purple-500 hover:from-pink-600 hover:to-purple-600 hover:scale-105 active:scale-95 text-white shadow-2xl"
                                            >
                                                🍀 Check My Luck!
                                            </button>
                                        ` : ''}
                                    </div>
                                ` : `
                                    <div class="text-center">
                                        <div class="mb-6">
                                            <div class="text-9xl font-bold mb-4 ${luckMsg.color}">
                                                ${this.displayScore}
                                            </div>
                                            <div class="text-4xl mb-3">
                                                ${luckMsg.emoji}
                                            </div>
                                            <div class="text-3xl font-bold ${luckMsg.color}">
                                                ${luckMsg.text}
                                            </div>
                                        </div>
                                        
                                        <div class="bg-white/5 rounded-2xl p-5 mb-6">
                                            <div class="flex items-center justify-center gap-2 text-blue-200 text-lg">
                                                <span class="text-2xl">⏰</span>
                                                <span>Come back tomorrow for another roll!</span>
                                            </div>
                                        </div>

                                        <button
                                            onclick="window.luckApp.shareScore()"
                                            class="w-full py-4 bg-gradient-to-r from-blue-500 to-cyan-500 hover:from-blue-600 hover:to-cyan-600 rounded-xl font-semibold text-white text-xl flex items-center justify-center gap-2 transition-all transform hover:scale-105 active:scale-95 shadow-xl"
                                        >
                                            <span class="text-2xl">📤</span>
                                            Share Your Score
                                        </button>
                                    </div>
                                `}

                                ${this.error ? `
                                    <div class="mt-6 p-4 bg-red-500/20 border-2 border-red-500/50 rounded-xl text-red-200 text-center">
                                        ${this.error}
                                    </div>
                                ` : ''}
                            </div>

                            <!-- Leaderboard -->
                            <div class="bg-white/10 backdrop-blur-lg rounded-3xl p-6 border border-white/20 shadow-2xl">
                                <div class="flex items-center gap-3 mb-6">
                                    <span class="text-3xl">🏆</span>
                                    <h2 class="text-3xl font-bold text-white">Today's Leaders</h2>
                                </div>
                                
                                ${this.leaderboard.length === 0 ? `
                                    <div class="text-center py-8">
                                        <div class="text-6xl mb-4">🎯</div>
                                        <p class="text-blue-200 text-xl">Be the first to roll today!</p>
                                    </div>
                                ` : `
                                    <div class="space-y-3">
                                        ${this.leaderboard.map((entry, index) => `
                                            <div class="flex items-center justify-between p-4 rounded-xl transition-all ${
                                                entry.username === this.userName 
                                                    ? 'bg-gradient-to-r from-purple-500/40 to-pink-500/40 border-2 border-purple-400/70 shadow-lg' 
                                                    : 'bg-white/5 hover:bg-white/10'
                                            }">
                                                <div class="flex items-center gap-4">
                                                    <span class="text-3xl w-10 text-center font-bold">
                                                        ${this.getMedalEmoji(index)}
                                                    </span>
                                                    <span class="text-white font-semibold text-lg">
                                                        ${entry.username}${entry.username === this.userName ? ' 👈' : ''}
                                                    </span>
                                                </div>
                                                <span class="text-yellow-300 font-bold text-2xl">${entry.score}</span>
                                            </div>
                                        `).join('')}
                                    </div>
                                `}
                            </div>

                            <!-- Footer -->
                            <div class="text-center mt-8 space-y-2">
                                <p class="text-blue-300 text-sm">🌙 Resets daily at midnight</p>
                                <p class="text-blue-400/60 text-xs">Built with ❤️ for Farcaster</p>
                            </div>
                        </div>
                    </div>
                `;
            }
        }

        // Initialize the app
        window.luckApp = new DailyLuckApp();
    </script>
</body>
</html>
