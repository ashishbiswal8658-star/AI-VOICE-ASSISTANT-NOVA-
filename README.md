# AI-VOICE-ASSISTANT-NOVA-
<!DOCTYPE html>
<html lang="or">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Nova — A premium AI Voice Assistant built with HTML, CSS, and JavaScript. Features speech recognition, text-to-speech, and intelligent command processing." />
  <meta name="keywords" content="AI, voice assistant, speech recognition, chatbot, Nova" />
  <meta name="author" content="Ashish Biswal" />
  <title>Nova — AI Voice Assistant</title>

  <!-- Stylesheet -->
  <link rel="stylesheet" href="css/styles.css" />

  <!-- Favicon (inline SVG as data URI) -->
  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🤖</text></svg>" />
</head>
<body>

  <!-- Animated Background -->
  <div class="bg-gradient"></div>
  <div class="particles" id="particles"></div>

  <!-- Main App -->
  <div class="app-container">

    <!-- ===== Header ===== -->
    <header class="app-header" id="app-header">
      <div class="avatar-container">
        <div class="avatar-orb" id="avatar-orb">
          <img src="assets/avatar.png" alt="Nova AI" />
        </div>
        <div class="avatar-status"></div>
      </div>

      <div class="header-info">
        <h1>Nova AI Assistant</h1>
        <p class="status-text" id="status-text">✨ Ready — Click mic or type a message</p>
      </div>

      <div class="header-actions">
        <select id="language-select" class="lang-select" aria-label="Select Language">
          <option value="en-US">English</option>
          <option value="hi-IN">हिंदी (Hindi)</option>
          <option value="or-IN">ଓଡ଼ିଆ (Odia)</option>
        </select>
        <button class="btn-icon" id="mute-btn" title="Toggle voice output" aria-label="Toggle voice output">🔊</button>
        <button class="btn-icon" id="clear-btn" title="Clear chat" aria-label="Clear chat">🗑️</button>
      </div>
    </header>

    <!-- ===== Welcome Screen ===== -->
    <div class="welcome-screen" id="welcome-screen">
      <div class="welcome-orb">
        <img src="assets/avatar.png" alt="Nova AI" />
      </div>
      <h2>Hey there! I'm Nova 👋</h2>
      <p>Your AI voice assistant. Click the microphone or type below to get started!</p>

      <div class="suggestions">
        <button class="suggestion-chip" id="chip-time">What time is it?</button>
        <button class="suggestion-chip" id="chip-joke">Tell me a joke</button>
        <button class="suggestion-chip" id="chip-fact">Fun fact</button>
        <button class="suggestion-chip" id="chip-quote">Motivational quote</button>
        <button class="suggestion-chip" id="chip-help">What can you do?</button>
        <button class="suggestion-chip" id="chip-calc">Calculate 42 * 7</button>
      </div>
    </div>

    <!-- ===== Chat Container ===== -->
    <div class="chat-container" id="chat-container"></div>

    <!-- Typing Indicator -->
    <div class="typing-indicator" id="typing-indicator">
      <div class="typing-dot"></div>
      <div class="typing-dot"></div>
      <div class="typing-dot"></div>
    </div>

    <!-- ===== Input Area ===== -->
    <div class="input-area">
      <div class="input-container">
        <input
          type="text"
          class="text-input"
          id="text-input"
          placeholder="Type your message..."
          autocomplete="off"
          aria-label="Message input"
        />

        <!-- Sound Visualizer -->
        <div class="visualizer" id="visualizer">
          <div class="visualizer-bar"></div>
          <div class="visualizer-bar"></div>
          <div class="visualizer-bar"></div>
          <div class="visualizer-bar"></div>
          <div class="visualizer-bar"></div>
        </div>

        <button class="mic-btn" id="mic-btn" title="Voice input (or press Space)" aria-label="Voice input">🎤</button>
        <button class="btn-send" id="send-btn" title="Send message" aria-label="Send message">➤</button>
      </div>
    </div>

  </div>

  <!-- Toast Notification -->
  <div class="toast" id="toast"></div>

  <!-- JavaScript Modules (order matters) -->
  <script src="js/speech.js"></script>
  <script src="js/commands.js"></script>
  <script src="js/ui.js"></script>
  <script src="js/app.js"></script>

</body>
</html>
