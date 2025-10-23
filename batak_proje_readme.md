// Kart destesi oluşturma
const suits = ["♠", "♥", "♦", "♣"];
const values = ["A", "K", "Q", "J", "10", "9", "8", "7", "6", "5", "4", "3", "2"];

function createDeck() {
  let deck = [];
  suits.forEach(suit => {
    values.forEach(value => {
      deck.push({ suit, value, color: suit === "♥" || suit === "♦" ? "red" : "black" });
    });
  });
  return deck;
}

function shuffle(deck) {
  for (let i = deck.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [deck[i], deck[j]] = [deck[j], deck[i]];
  }
  return deck;
}

function dealCards(deck) {
  return [deck.slice(0,13), deck.slice(13,26), deck.slice(26,39), deck.slice(39,52)];
}

let scores = [0,0,0,0]; // Bot1, Bot2, Bot3, Sen

function renderHands(hands) {
  const botTop = document.getElementById("bot-top");
  const botLeft = document.getElementById("bot-left");
  const botRight = document.getElementById("bot-right");
  const player = document.getElementById("player");

  hands[3].forEach(card => {
    const div = document.createElement("div");
    div.className = `card ${card.color === "red" ? "red" : ""}`;
    div.textContent = card.value + card.suit;
    div.addEventListener('click', () => playCard(div, card));
    player.appendChild(div);
  });

  botTop.innerHTML = '<div class="card back">?</div>'.repeat(13);
  botLeft.innerHTML = '<div class="card back">?</div>'.repeat(13);
  botRight.innerHTML = '<div class="card back">?</div>'.repeat(13);

  botTop.insertAdjacentHTML('afterend', '<div class="player-name">Bot 1</div>');
  botLeft.insertAdjacentHTML('afterend', '<div class="player-name vertical">Bot 2</div>');
  botRight.insertAdjacentHTML('afterend', '<div class="player-name vertical">Bot 3</div>');
  player.insertAdjacentHTML('afterend', '<div class="player-name">Sen</div>');

  const table = document.createElement('div');
  table.id = 'table-center';
  table.style.position = 'absolute';
  table.style.top = '50%';
  table.style.left = '50%';
  table.style.transform = 'translate(-50%, -50%)';
  table.style.display = 'flex';
  table.style.gap = '20px';
  document.getElementById('game-table').appendChild(table);
}

function cardValue(card) {
  if(card.value === 'A') return 14;
  if(card.value === 'K') return 13;
  if(card.value === 'Q') return 12;
  if(card.value === 'J') return 11;
  return parseInt(card.value);
}

function playCard(div, card) {
  div.remove();
  const table = document.getElementById('table-center');
  const played = document.createElement('div');
  played.className = `card ${card.color === 'red' ? 'red' : ''}`;
  played.textContent = card.value + card.suit;
  table.appendChild(played);

  // Botlar sırayla kart oynasın
  let botCards = [hands[0].pop(), hands[1].pop(), hands[2].pop()];
  botCards.forEach(c => {
    const p = document.createElement('div');
    p.className = `card ${c.color === 'red' ? 'red' : ''}`;
    p.textContent = c.value + c.suit;
    table.appendChild(p);
  });

  // Kazananı belirle
  let allCards = [card, ...botCards];
  let maxVal = -1;
  let winner = -1;
  allCards.forEach((c, i) => {
    let val = cardValue(c);
    if(val > maxVal){
      maxVal = val;
      winner = i;
    }
  });
  scores[winner]++;
  alert(`El kazanan: ${winner===3?'Sen':'Bot '+(winner+1)}\nSkor: Sen ${scores[3]} - Bot1 ${scores[0]} - Bot2 ${scores[1]} - Bot3 ${scores[2]}`);

  // Ortayı temizle ve yeni el başlat
  table.innerHTML = '';
} 

// Başlat
let deck = shuffle(createDeck());
let hands = dealCards(deck);
renderHands(hands);

