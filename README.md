# dino
<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <title>Dino Game</title>
    <style>
        body { margin: 0; display: flex; justify-content: center; align-items: center; height: 100vh; background-color: #f7f7f7; font-family: sans-serif; }
        canvas { border-bottom: 2px solid #535353; background-color: #fff; }
        .info { position: absolute; top: 20px; color: #535353; }
    </style>
</head>
<body>
    <div class="info">Натисніть <b>Пробіл</b> або <b>Екран</b>, щоб стрибнути</div>
    <canvas id="game"></canvas>

    <script>
        const canvas = document.getElementById('game');
        const ctx = canvas.getContext('2d');

        canvas.width = 800;
        canvas.height = 200;

        let score = 0;
        let gameSpeed = 5;
        let isGameOver = false;

        const dino = {
            x: 50, y: 150, w: 40, h: 40,
            dy: 0, jumpForce: 12, gravity: 0.6, grounded: false
        };

        const obstacles = [];

        function spawnObstacle() {
            let size = Math.random() * (50 - 20) + 20;
            obstacles.push({ x: canvas.width, y: canvas.height - size, w: 20, h: size });
        }

        function update() {
            if (isGameOver) return;

            // Гравітація та стрибок
            if (!dino.grounded) {
                dino.dy += dino.gravity;
                dino.y += dino.dy;
            }

            if (dino.y + dino.h >= canvas.height) {
                dino.y = canvas.height - dino.h;
                dino.grounded = true;
            }

            // Обробка перешкод
            if (Math.random() < 0.01) spawnObstacle();

            obstacles.forEach((obs, i) => {
                obs.x -= gameSpeed;
                if (obs.x + obs.w < 0) {
                    obstacles.splice(i, 1);
                    score++;
                }

                // Перевірка зіткнення
                if (dino.x < obs.x + obs.w && dino.x + dino.w > obs.x &&
                    dino.y < obs.y + obs.h && dino.y + dino.h > obs.y) {
                    isGameOver = true;
                }
            });

            gameSpeed += 0.001; // Поступове прискорення
        }

        function draw() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // Малюємо Дино (квадрат)
            ctx.fillStyle = "#535353";
            ctx.fillRect(dino.x, dino.y, dino.w, dino.h);

            // Малюємо перешкоди (кактуси)
            ctx.fillStyle = "green";
            obstacles.forEach(obs => ctx.fillRect(obs.x, obs.y, obs.w, obs.h));

            // Рахунок
            ctx.fillStyle = "black";
            ctx.fillText(`Рахунок: ${score}`, 700, 30);

            if (isGameOver) {
                ctx.font = "30px Arial";
                ctx.fillText("ГРА ЗАКІНЧЕНА! Оновіть сторінку", 200, 100);
            }
        }

        function loop() {
            update();
            draw();
            requestAnimationFrame(loop);
        }

        window.addEventListener('keydown', (e) => {
            if (e.code === 'Space' && dino.grounded) {
                dino.dy = -dino.jumpForce;
                dino.grounded = false;
            }
        });

        loop();
    </script>
</body>
</html>
