body {
  background: linear-gradient(145deg, #f7f3e9 0%, #e8e0d0 100%);
  font-family: 'Inter', sans-serif;
  padding: 1.5rem;
  color: #1e2a2e;
  min-height: 100vh;
}

/* main container with card effect */
.lesson-container {
  max-width: 1300px;
  margin: 0 auto;
  background: #fffef7;
  border-radius: 2.5rem;
  box-shadow: 0 20px 35px -12px rgba(0, 0, 0, 0.2);
  overflow: hidden;
  transition: all 0.2s ease;
}

/* header with Tanzanian vibes */
.hero {
  background: linear-gradient(135deg, #1e5f4b 0%, #0b3b2f 100%);
  padding: 2rem 2rem 1.8rem 2rem;
  color: white;
  border-bottom: 6px solid #f4c542;
}

.hero h1 {
  font-size: 2.2rem;
  font-weight: 700;
  letter-spacing: -0.3px;
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}

.hero h1 i {
  background: #f4c542;
  color: #1e5f4b;
  padding: 10px;
  border-radius: 50%;
  font-size: 1.4rem;
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}

.hero p {
  margin-top: 0.75rem;
  font-size: 1.15rem;
  opacity: 0.9;
  font-weight: 400;
  max-width: 85%;
}

.student-badge {
  display: inline-flex;
  background: rgba(255,255,240,0.2);
  backdrop-filter: blur(4px);
  padding: 0.4rem 1rem;
  border-radius: 40px;
  font-size: 0.9rem;
  margin-top: 1rem;
  align-items: center;
  gap: 10px;
}

/* two column layout: left explanation, right interactive */
.content-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  padding: 2rem 2rem 2.5rem 2rem;
}

@media (max-width: 850px) {
  .content-grid {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
  .hero p {
    max-width: 100%;
  }
}

/* Left side: teaching card */
.teaching-card {
  background: #fefaf0;
  border-radius: 1.8rem;
  padding: 1.5rem;
  box-shadow: 0 8px 20px rgba(0,0,0,0.05);
  border: 1px solid #f0e2c5;
}

.section-title {
  font-size: 1.6rem;
  font-weight: 700;
  border-left: 6px solid #f4c542;
  padding-left: 1rem;
  margin-bottom: 1rem;
  color: #1e2a2e;
}

.definition {
  background: #e9f3ef;
  padding: 1rem 1.2rem;
  border-radius: 1.2rem;
  margin-bottom: 1.5rem;
  font-weight: 500;
  border-left: 4px solid #1e5f4b;
}

.term-list {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  margin: 1.2rem 0;
}

.term-item {
  background: white;
  border-radius: 60px;
  padding: 0.4rem 1rem;
  font-size: 0.9rem;
  font-weight: 600;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
  font-family: 'Fira Code', monospace;
  border: 1px solid #ddd0b6;
}

.example-box {
  background: #f3ede2;
  border-radius: 1.2rem;
  padding: 1rem 1.2rem;
  margin: 1.2rem 0;
}

.example-box h3 {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 700;
  margin-bottom: 0.75rem;
  color: #1e5f4b;
}

.math {
  font-family: 'Fira Code', monospace;
  font-size: 1.1rem;
  background: #1e2a2e;
  color: #f9f6e6;
  display: inline-block;
  padding: 0.2rem 0.7rem;
  border-radius: 20px;
}

.student-note {
  background: #fff2db;
  padding: 1rem;
  border-radius: 1rem;
  font-style: italic;
  margin-top: 1.2rem;
  border-left: 4px solid #f4c542;
  font-weight: 500;
}

.student-note i {
  color: #b45f1b;
  margin-right: 6px;
}

/* Right side: interactive workshop */
.workshop-card {
  background: white;
  border-radius: 1.8rem;
  padding: 1.5rem;
  box-shadow: 0 8px 20px rgba(0,0,0,0.1);
  border: 1px solid #e6dcc8;
}

.expr-builder {
  background: #f8f4ea;
  border-radius: 1.2rem;
  padding: 1rem;
  margin-bottom: 1.8rem;
}

.input-group {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 1rem 0;
  align-items: center;
}

.input-group label {
  font-weight: 600;
  background: #e0d6c2;
  padding: 0.2rem 0.9rem;
  border-radius: 30px;
  font-size: 0.8rem;
}

input, select {
  padding: 0.65rem 1rem;
  border-radius: 40px;
  border: 1px solid #cdbc9a;
  background: white;
  font-family: 'Inter', monospace;
  font-size: 0.95rem;
  outline: none;
  flex: 1;
  min-width: 120px;
}

button {
  background: #1e5f4b;
  border: none;
  color: white;
  padding: 0.7rem 1.2rem;
  border-radius: 40px;
  font-weight: 600;
  cursor: pointer;
  transition: 0.2s;
  font-size: 0.9rem;
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

button:hover {
  background: #134b3b;
  transform: scale(0.97);
  box-shadow: 0 2px 8px rgba(0,0,0,0.2);
}

.result-area {
  background: #eef1e6;
  border-radius: 1.2rem;
  padding: 1rem;
  margin-top: 1rem;
  font-family: 'Fira Code', monospace;
  font-size: 1rem;
}

.eval-box {
  background: #1e2a2e;
  color: #f9eec1;
  padding: 1rem;
  border-radius: 1rem;
  margin-top: 1rem;
}

.eval-box p {
  margin: 5px 0;
}

hr {
  margin: 1rem 0;
  border: 0;
  height: 2px;
  background: linear-gradient(to right, #f4c542, #e2cf9e);
}

.footer {
  text-align: center;
  font-size: 0.8rem;
  padding: 1rem 2rem;
  background: #faf5e6;
  border-top: 1px solid #e2d6be;
  color: #3b4a3f;
}

.highlight {
  color: #c17b2e;
  font-weight: bold;
}
