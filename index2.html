const PRODUCTS = [
  { id: 1, name: '시오 소금빵', cat: 'bread', tag: 'BEST', price: 3300, img: 'images/photos/salt.png', desc: '버터와 빙하소금의 겉바속촉 소금빵' },
  { id: 2, name: '이즈니 버터 크루아상', cat: 'pastry', tag: '인기', price: 4200, img: 'images/photos/croissant.png', desc: '결이 살아있는 정통 크루아상' },
  { id: 3, name: '통단팥 브리오슈', cat: 'bread', tag: '스테디', price: 3500, img: 'images/photos/redbean.png', desc: '국내산 통단팥과 호두 단팥빵' },
  { id: 4, name: '발효 탕종 우유식빵', cat: 'bread', tag: '당일', price: 5500, img: 'images/photos/loaf.png', desc: '촉촉한 1등급 우유 식빵' },
  { id: 5, name: '다크 초코칩 머핀', cat: 'dessert', tag: '달콤', price: 3800, img: 'images/photos/muffin.png', desc: '다크 초콜릿이 듬뿍 든 머핀' },
  { id: 6, name: '딸기 생크림 홀케이크', cat: 'dessert', tag: '예약', price: 29000, img: 'images/photos/cake.png', desc: '생크림과 생딸기 홀케이크' },
  { id: 7, name: '갈릭 바게트 러스크', cat: 'bread', tag: '고소', price: 4500, img: 'images/photos/garlic.png', desc: '마늘 버터 바게트 러스크' },
  { id: 8, name: '시나몬 롤 데니쉬', cat: 'pastry', tag: '신메뉴', price: 4600, img: 'images/photos/cinnamon.png', desc: '시나몬 슈가와 글레이즈 데니쉬' },
  { id: 9, name: '무화과 호밀 사워도우', cat: 'bread', tag: '건강빵', price: 6200, img: 'images/photos/sourdough.png', desc: '무화과·호밀 천연발효 사워도우' },
  { id: 10, name: '에그 바닐라 타르트', cat: 'dessert', tag: '간식', price: 3600, img: 'images/photos/tart.png', desc: '바닐라빈 커스터드 타르트' }
];

const STORES = [
  { name: '안동 중앙본점', region: 'main', type: '본점·직영', addr: '경북 안동시 경동로 1375', time: '07:30 - 22:00' },
  { name: '서울 성수 연무장점', region: 'main', type: '직영', addr: '서울 성동구 연무장길 45', time: '08:00 - 22:30' },
  { name: '대구 동성로 가맹점', region: 'franchise', type: '가맹', addr: '대구 중구 동성로2길 28', time: '08:00 - 22:00' },
  { name: '부산 서면 전포가맹점', region: 'franchise', type: '가맹', addr: '부산 부산진구 전포대로 199', time: '08:30 - 22:00' }
];

const INQUIRIES = [
  { type: '단체 주문', name: '김*수', content: '금요일 오전 10시 소금빵 30개 픽업 문의' },
  { type: '케이크 예약', name: '이*연', content: '홀케이크 레터링 문의' }
];

let cart = [];
let user = null;
let activeCat = 'all';
let activeRegion = 'all';

function renderProducts() {
  const list = activeCat === 'all' ? PRODUCTS : PRODUCTS.filter(p => p.cat === activeCat);
  document.getElementById('product-grid').innerHTML = list.map(p => {
    const salePrice = user ? Math.floor(p.price * 0.9) : p.price;
    return `
      <article class="card">
        <div class="thumb">
          <span class="tag">${p.tag}</span>
          <img src="${p.img}" alt="${p.name}" />
        </div>
        <div class="card-body">
          <h3>${p.name}</h3>
          <p>${p.desc}</p>
          <div class="card-foot">
            <div>
              ${user ? `<span class="orig">${p.price.toLocaleString()}원</span>` : ''}
              <span class="price">${salePrice.toLocaleString()}원</span>
            </div>
            <button class="btn btn-dark" type="button" onclick="addCart(${p.id})">담기</button>
          </div>
        </div>
      </article>
    `;
  }).join('');
}

function renderStores() {
  const list = activeRegion === 'all' ? STORES : STORES.filter(s => s.region === activeRegion);
  document.getElementById('store-grid').innerHTML = list.map(s => `
    <div class="info-box">
      <span class="badge" style="margin-bottom:6px;">${s.type}</span>
      <h3>${s.name}</h3>
      <p>${s.addr}</p>
      <p>${s.time}</p>
    </div>
  `).join('');
}

function renderInquiries() {
  document.getElementById('inq-list').innerHTML = INQUIRIES.map(i => `
    <li class="inq-item">
      <strong>[${i.type}] ${i.name}</strong>
      <p>${i.content}</p>
    </li>
  `).join('');
}

function addCart(id) {
  const item = PRODUCTS.find(p => p.id === id);
  const found = cart.find(c => c.id === id);
  if (found) found.qty += 1;
  else cart.push({ ...item, qty: 1 });
  updateCart();
}

function removeCart(id) {
  cart = cart.filter(c => c.id !== id);
  updateCart();
}

function updateCart() {
  const rate = parseFloat(document.getElementById('disc-sel').value);
  const qty = cart.reduce((a, b) => a + b.qty, 0);
  const sub = cart.reduce((a, b) => a + b.price * b.qty, 0);
  const fin = sub - Math.floor(sub * rate);

  document.getElementById('cart-count').textContent = qty;
  document.getElementById('sub-val').textContent = sub.toLocaleString() + '원';
  document.getElementById('fin-val').textContent = fin.toLocaleString() + '원';

  document.getElementById('cart-items').innerHTML = cart.length === 0
    ? '<li style="color:var(--muted); text-align:center; padding:24px 0;">장바구니가 비어 있습니다.</li>'
    : cart.map(c => `
        <li class="cart-row">
          <span>${c.name} × ${c.qty} (${(c.price * c.qty).toLocaleString()}원)</span>
          <button class="btn btn-line" style="padding:4px 8px;" type="button" onclick="removeCart(${c.id})">삭제</button>
        </li>
      `).join('');
}

document.addEventListener('DOMContentLoaded', () => {
  renderProducts();
  renderStores();
  renderInquiries();
  updateCart();

  document.querySelectorAll('.filter-btn:not(.store-tab)').forEach(b => {
    b.addEventListener('click', () => {
      document.querySelectorAll('.filter-btn:not(.store-tab)').forEach(x => x.classList.remove('active'));
      b.classList.add('active');
      activeCat = b.dataset.cat;
      renderProducts();
    });
  });

  document.querySelectorAll('.store-tab').forEach(t => {
    t.addEventListener('click', () => {
      document.querySelectorAll('.store-tab').forEach(x => x.classList.remove('active'));
      t.classList.add('active');
      activeRegion = t.dataset.region;
      renderStores();
    });
  });

  const modal = document.getElementById('login-modal');
  const note = document.getElementById('member-note');
  document.getElementById('login-btn').addEventListener('click', () => {
    if (user) {
      user = null;
      document.getElementById('login-btn').textContent = '로그인';
      note.textContent = '로그인 시 전 품목 10% 회원 할인 적용';
      note.classList.remove('member-on');
      document.getElementById('disc-sel').value = '0';
      renderProducts();
      updateCart();
      return;
    }
    modal.classList.add('open');
  });
  document.getElementById('login-cancel').addEventListener('click', () => modal.classList.remove('open'));
  document.getElementById('login-form').addEventListener('submit', e => {
    e.preventDefault();
    user = document.getElementById('uid').value.trim();
    if (!user) return;
    document.getElementById('login-btn').textContent = `${user}님 (로그아웃)`;
    note.textContent = `${user}님 회원 10% 할인가 적용 중`;
    note.classList.add('member-on');
    document.getElementById('disc-sel').value = '0.10';
    modal.classList.remove('open');
    renderProducts();
    updateCart();
  });

  document.getElementById('inq-form').addEventListener('submit', e => {
    e.preventDefault();
    INQUIRIES.unshift({
      type: document.getElementById('inq-type').value,
      name: document.getElementById('inq-name').value.trim(),
      content: document.getElementById('inq-content').value.trim()
    });
    renderInquiries();
    e.target.reset();
    alert('문의가 접수되었습니다.');
  });

  const drawer = document.getElementById('cart-drawer');
  document.getElementById('cart-btn').addEventListener('click', () => drawer.classList.add('open'));
  document.getElementById('cart-close').addEventListener('click', () => drawer.classList.remove('open'));
  document.getElementById('disc-sel').addEventListener('change', updateCart);
  document.getElementById('order-btn').addEventListener('click', () => {
    if (!cart.length) return alert('메뉴를 먼저 담아주세요.');
    alert(`예약 주문이 완료되었습니다. (${document.getElementById('fin-val').textContent})`);
    cart = [];
    updateCart();
    drawer.classList.remove('open');
  });
});
