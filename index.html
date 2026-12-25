<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Faster Game</title>
  <style>
    body { font-family: system-ui, sans-serif; text-align: center; padding: 40px 16px; background: #111; color: #fff; }
    button { font-size: 20px; padding: 16px 28px; border: 0; border-radius: 12px; background: #22c55e; color: #000; font-weight: 700; }
    #msg { font-size: 22px; margin: 24px 0; }
  </style>
</head>
<body>
  <h1>Faster Game</h1>
  <div id="msg">Green bhayepaxi tap gara!</div>
  <button id="btn">Start</button>
  <script>
    const btn = document.getElementById('btn');
    const msg = document.getElementById('msg');
    let state = 'idle', startTime = 0, timer;

    btn.onclick = () => {
      if (state === 'idle' || state === 'done') {
        state = 'wait';
        btn.textContent = 'Wait...';
        btn.style.background = '#ef4444';
        msg.textContent = 'Green huna kura...';
        timer = setTimeout(() => {
          state = 'go';
          startTime = performance.now();
          btn.textContent = 'TAP NOW!';
          btn.style.background = '#22c55e';
          msg.textContent = 'Aba thicha!';
        }, 1000 + Math.random() * 2500);
      } else if (state === 'wait') {
        clearTimeout(timer);
        state = 'done';
        btn.textContent = 'Retry';
        btn.style.background = '#f59e0b';
        msg.textContent = 'Chhito bhayo! Feri try gara.';
      } else if (state === 'go') {
        const ms = Math.round(performance.now() - startTime);
        state = 'done';
        btn.textContent = 'Play Again';
        btn.style.background = '#38bdf8';
        msg.textContent = `Time: ${ms} ms`;
      }
    };
  </script>
</body>
</html>
