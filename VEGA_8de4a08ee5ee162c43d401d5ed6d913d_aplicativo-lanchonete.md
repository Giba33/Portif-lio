<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#f97316">
  <title>Pedido da Lanchonete</title>
  <style>
    :root{--orange:#f97316;--dark:#202124;--muted:#687078;--line:#e8e8e8;--bg:#fffaf5}
    *{box-sizing:border-box}
    body{margin:0;background:var(--bg);color:var(--dark);font:16px/1.45 system-ui,-apple-system,Segoe UI,sans-serif}
    header{background:linear-gradient(120deg,#f97316,#fb923c);color:#fff;padding:26px max(20px,calc((100% - 1100px)/2))}
    header h1{margin:0;font-size:clamp(1.5rem,4vw,2rem)}
    header p{margin:5px 0 0;opacity:.94}
    main{max-width:1100px;margin:24px auto;padding:0 18px 40px;display:grid;grid-template-columns:minmax(0,1.6fr) minmax(290px,.9fr);gap:22px}
    h2{font-size:1.2rem;margin:0 0 14px}
    .panel{background:white;border:1px solid var(--line);border-radius:16px;padding:18px;box-shadow:0 5px 18px #20180d0a}
    .menu-head{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:14px}
    .menu-head h2{margin:0}
    .search{width:min(230px,50%);border:1px solid var(--line);border-radius:10px;padding:10px 12px;font:inherit}
    .items{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
    .item{border:1px solid var(--line);border-radius:12px;padding:13px;display:flex;justify-content:space-between;align-items:center;gap:10px;min-height:74px}
    .item strong{display:block;font-size:.98rem}
    .item small{color:var(--muted)}
    button{font:inherit;cursor:pointer}
    .add{border:0;border-radius:9px;background:#fff0e4;color:#c44b00;font-weight:750;padding:9px 12px}
    .add:hover{background:#ffe2cb}
    .cart-list{list-style:none;padding:0;margin:0}
    .cart-row{padding:12px 0;border-bottom:1px solid var(--line);display:grid;grid-template-columns:1fr auto;gap:8px}
    .cart-row:last-child{border-bottom:0}
    .cart-name{font-weight:650}
    .cart-price{font-size:.9rem;color:var(--muted)}
    .qty{display:flex;align-items:center;gap:9px}
    .qty button{width:29px;height:29px;border:1px solid var(--line);background:white;border-radius:8px;font-weight:700}
    .empty{color:var(--muted);padding:12px 0}
    .total{border-top:1px solid var(--line);padding-top:14px;margin-top:8px;display:flex;justify-content:space-between;font-size:1.15rem;font-weight:800}
    .payment{margin-top:18px}
    .payment label{display:flex;align-items:center;gap:9px;padding:9px 0;cursor:pointer}
    .payment input{accent-color:var(--orange);width:17px;height:17px}
    .finish{width:100%;margin-top:14px;background:var(--orange);color:white;border:0;border-radius:11px;padding:13px;font-weight:800}
    .finish:hover{background:#ea650c}
    .notice{margin:12px 0 0;color:var(--muted);font-size:.83rem}
    .admin{margin-top:16px}
    details summary{font-weight:700;cursor:pointer}
    .admin p{color:var(--muted);font-size:.88rem}
    .edit-list{display:grid;gap:8px;margin-top:10px}
    .edit-row{display:grid;grid-template-columns:1fr 100px;gap:8px}
    input[type=text],input[type=number]{min-width:0;border:1px solid var(--line);border-radius:8px;padding:9px;font:inherit}
    .save{border:0;border-radius:9px;padding:10px 13px;background:#262626;color:white;font-weight:700;margin-top:10px}
    .toast{position:fixed;inset:auto 16px 18px;max-width:500px;margin:auto;background:#242424;color:white;padding:14px 17px;border-radius:12px;box-shadow:0 8px 25px #0003;display:none}
    @media(max-width:760px){main{grid-template-columns:1fr;margin-top:16px}.items{grid-template-columns:1fr}.panel{padding:15px}.cart-panel{order:-1}}
  </style>
</head>
<body>
  <header>
    <h1>🍔 Pedido da Lanchonete</h1>
    <p>Escolha seus itens, informe as quantidades e selecione como deseja pagar.</p>
  </header>
  <main>
    <section class="panel">
      <div class="menu-head">
        <h2>Cardápio</h2>
        <input id="search" class="search" type="search" placeholder="Buscar item" aria-label="Buscar item">
      </div>
      <div id="items" class="items"></div>
      <section class="admin">
        <details>
          <summary>Configurar os 20 itens e valores</summary>
          <p>Edite nomes e preços. As alterações ficam salvas neste dispositivo.</p>
          <div id="editList" class="edit-list"></div>
          <button id="saveMenu" class="save" type="button">Salvar cardápio</button>
        </details>
      </section>
    </section>
    <aside class="panel cart-panel">
      <h2>Seu pedido</h2>
      <ul id="cart" class="cart-list"></ul>
      <div id="empty" class="empty">Seu carrinho está vazio.</div>
      <div class="total"><span>Total</span><span id="total">R$ 0,00</span></div>
      <section class="payment">
        <h2>Forma de pagamento</h2>
        <label><input type="radio" name="payment" value="Dinheiro"> Dinheiro</label>
        <label><input type="radio" name="payment" value="Cartão de Crédito"> Cartão de Crédito</label>
        <label><input type="radio" name="payment" value="Cartão de Débito"> Cartão de Débito</label>
        <label><input type="radio" name="payment" value="PIX"> PIX</label>
      </section>
      <button id="placeOrder" class="finish" type="button">Finalizar pedido</button>
      <p class="notice">Protótipo demonstrativo: não processa pagamentos nem envia pedidos a uma loja.</p>
    </aside>
  </main>
  <div id="toast" class="toast" role="status" aria-live="polite"></div>
  <script>
    const money = n => new Intl.NumberFormat('pt-BR',{style:'currency',currency:'BRL'}).format(n);
    const initial = Array.from({length:20},(_,i)=>({name:`Lanche ${String(i+1).padStart(2,'0')}`,price:0}));
    let menu = JSON.parse(localStorage.getItem('snack-menu') || 'null') || initial;
    let cart = {};
    const itemsEl=document.getElementById('items'), cartEl=document.getElementById('cart');
    const toastEl=document.getElementById('toast');
    function renderMenu(){
      const q=document.getElementById('search').value.trim().toLocaleLowerCase('pt-BR');
      itemsEl.innerHTML='';
      menu.forEach((item,i)=>{
        if(!item.name.toLocaleLowerCase('pt-BR').includes(q)) return;
        const card=document.createElement('article'); card.className='item';
        const info=document.createElement('div');
        const name=document.createElement('strong'); name.textContent=item.name || `Lanche ${i+1}`;
        const price=document.createElement('small'); price.textContent=money(Number(item.price)||0);
        info.append(name,price);
        const add=document.createElement('button'); add.className='add'; add.type='button'; add.textContent='Adicionar';
        add.addEventListener('click',()=>{cart[i]=(cart[i]||0)+1;renderCart()});
        card.append(info,add); itemsEl.append(card);
      });
      if(!itemsEl.children.length) itemsEl.innerHTML='<p class="empty">Nenhum item encontrado.</p>';
    }
    function renderCart(){
      cartEl.innerHTML=''; let total=0; const entries=Object.entries(cart).filter(([,qty])=>qty>0);
      document.getElementById('empty').style.display=entries.length?'none':'block';
      entries.forEach(([key,qty])=>{
        const i=Number(key), item=menu[i], line=(Number(item.price)||0)*qty; total+=line;
        const li=document.createElement('li'); li.className='cart-row';
        const info=document.createElement('div');
        const name=document.createElement('div'); name.className='cart-name'; name.textContent=item.name||`Lanche ${i+1}`;
        const price=document.createElement('div'); price.className='cart-price'; price.textContent=`${qty} × ${money(Number(item.price)||0)} = ${money(line)}`;
        info.append(name,price);
        const controls=document.createElement('div'); controls.className='qty';
        [['−',-1],['+',1]].forEach(([label,delta])=>{const b=document.createElement('button');b.type='button';b.textContent=label;b.setAttribute('aria-label',`${delta<0?'Diminuir':'Aumentar'} quantidade de ${name.textContent}`);b.onclick=()=>{cart[i]+=delta;if(cart[i]<=0)delete cart[i];renderCart()};controls.append(b)});
        li.append(info,controls);cartEl.append(li);
      });
      document.getElementById('total').textContent=money(total);
    }
    function renderEditor(){
      const list=document.getElementById('editList');list.innerHTML='';
      menu.forEach((item,i)=>{
        const row=document.createElement('div');row.className='edit-row';
        const name=document.createElement('input');name.type='text';name.maxLength=45;name.value=item.name;name.placeholder=`Nome do item ${i+1}`;name.setAttribute('aria-label',`Nome do item ${i+1}`);
        const price=document.createElement('input');price.type='number';price.min='0';price.step='0.01';price.value=Number(item.price)||0;price.placeholder='Preço';price.setAttribute('aria-label',`Preço do item ${i+1}`);
        row.append(name,price);list.append(row);
      });
    }
    document.getElementById('search').addEventListener('input',renderMenu);
    document.getElementById('saveMenu').addEventListener('click',()=>{
      menu=[...document.querySelectorAll('.edit-row')].map((row,i)=>{
        const fields=row.querySelectorAll('input');
        return {name:fields[0].value.trim()||`Lanche ${String(i+1).padStart(2,'0')}`,price:Math.max(0,Number(fields[1].value)||0)};
      });
      localStorage.setItem('snack-menu',JSON.stringify(menu));cart={};renderMenu();renderCart();showToast('Cardápio salvo neste dispositivo.');
    });
    document.getElementById('placeOrder').addEventListener('click',()=>{
      const payment=document.querySelector('input[name="payment"]:checked');
      if(!Object.values(cart).some(q=>q>0)){showToast('Adicione pelo menos um item ao pedido.');return}
      if(!payment){showToast('Selecione uma forma de pagamento.');return}
      const total=Object.entries(cart).reduce((sum,[i,q])=>sum+(Number(menu[i].price)||0)*q,0);
      showToast(`Pedido demonstrativo registrado: ${money(total)} • ${payment.value}.`);
    });
    function showToast(text){toastEl.textContent=text;toastEl.style.display='block';clearTimeout(showToast.timer);showToast.timer=setTimeout(()=>toastEl.style.display='none',4200)}
    renderMenu();renderCart();renderEditor();
  </script>
</body>
</html>
