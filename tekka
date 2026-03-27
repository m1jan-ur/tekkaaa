import { useState, useEffect, useCallback } from "react";

const STORAGE_KEY = "moneytracker_v1";

const generateId = () => Math.random().toString(36).substr(2, 9);

const formatCurrency = (amount) =>
  new Intl.NumberFormat("en-US", { style: "currency", currency: "USD" }).format(amount || 0);

const formatDate = (iso) => {
  const d = new Date(iso);
  return d.toLocaleDateString("en-US", { month: "short", day: "numeric", year: "numeric", hour: "2-digit", minute: "2-digit" });
};

const EXPENSE_CATEGORIES = ["Food", "Transport", "Housing", "Health", "Shopping", "Entertainment", "Utilities", "Education", "Other"];
const CATEGORY_ICONS = { Food: "🍔", Transport: "🚗", Housing: "🏠", Health: "💊", Shopping: "🛍️", Entertainment: "🎬", Utilities: "⚡", Education: "📚", Other: "📦" };

const defaultData = { expenses: [], lendBorrow: [], income: [] };

export default function App() {
  const [data, setData] = useState(defaultData);
  const [tab, setTab] = useState("dashboard");
  const [modal, setModal] = useState(null); // { type, payload }
  const [loaded, setLoaded] = useState(false);

  useEffect(() => {
    (async () => {
      try {
        const res = await window.storage.get(STORAGE_KEY);
        if (res?.value) setData(JSON.parse(res.value));
      } catch (_) {}
      setLoaded(true);
    })();
  }, []);

  const save = useCallback(async (newData) => {
    setData(newData);
    try { await window.storage.set(STORAGE_KEY, JSON.stringify(newData)); } catch (_) {}
  }, []);

  // ─── Expense actions ───────────────────────────────────────────────
  const addExpense = (name, category, amount, note) => {
    const entry = { id: generateId(), name, category, amount: parseFloat(amount), note, history: [{ id: generateId(), type: "initial", amount: parseFloat(amount), note: note || "Initial entry", date: new Date().toISOString() }], createdAt: new Date().toISOString() };
    save({ ...data, expenses: [entry, ...data.expenses] });
    setModal(null);
  };

  const adjustExpense = (id, type, amount, note) => {
    const amt = parseFloat(amount);
    const updated = data.expenses.map(e => {
      if (e.id !== id) return e;
      const newAmt = type === "add" ? e.amount + amt : Math.max(0, e.amount - amt);
      return { ...e, amount: newAmt, history: [{ id: generateId(), type, amount: amt, note: note || "", date: new Date().toISOString() }, ...e.history] };
    });
    save({ ...data, expenses: updated });
    setModal(null);
  };

  const deleteExpense = (id) => { save({ ...data, expenses: data.expenses.filter(e => e.id !== id) }); setModal(null); };

  // ─── Lend/Borrow actions ───────────────────────────────────────────
  const addLendBorrow = (person, lbType, amount, note) => {
    const entry = { id: generateId(), person, type: lbType, amount: parseFloat(amount), status: "active", note, history: [{ id: generateId(), type: "initial", amount: parseFloat(amount), note: note || "Initial entry", date: new Date().toISOString() }], createdAt: new Date().toISOString() };
    save({ ...data, lendBorrow: [entry, ...data.lendBorrow] });
    setModal(null);
  };

  const adjustLendBorrow = (id, adjustType, amount, note) => {
    const amt = parseFloat(amount);
    const updated = data.lendBorrow.map(lb => {
      if (lb.id !== id) return lb;
      const newAmt = adjustType === "add" ? lb.amount + amt : Math.max(0, lb.amount - amt);
      const status = newAmt === 0 ? "settled" : "active";
      return { ...lb, amount: newAmt, status, history: [{ id: generateId(), type: adjustType, amount: amt, note: note || "", date: new Date().toISOString() }, ...lb.history] };
    });
    save({ ...data, lendBorrow: updated });
    setModal(null);
  };

  const settleLendBorrow = (id) => {
    const updated = data.lendBorrow.map(lb => lb.id !== id ? lb : { ...lb, amount: 0, status: "settled", history: [{ id: generateId(), type: "settled", amount: lb.amount, note: "Marked as settled", date: new Date().toISOString() }, ...lb.history] });
    save({ ...data, lendBorrow: updated });
    setModal(null);
  };

  const deleteLendBorrow = (id) => { save({ ...data, lendBorrow: data.lendBorrow.filter(lb => lb.id !== id) }); setModal(null); };

  // ─── Income actions ────────────────────────────────────────────────
  const addIncome = (source, amount, note) => {
    const entry = { id: generateId(), source, amount: parseFloat(amount), note, date: new Date().toISOString() };
    save({ ...data, income: [entry, ...data.income] });
    setModal(null);
  };

  const deleteIncome = (id) => save({ ...data, income: data.income.filter(i => i.id !== id) });

  // ─── Summary stats ─────────────────────────────────────────────────
  const totalExpenses = data.expenses.reduce((s, e) => s + e.amount, 0);
  const totalIncome = data.income.reduce((s, i) => s + i.amount, 0);
  const totalLent = data.lendBorrow.filter(l => l.type === "lent" && l.status === "active").reduce((s, l) => s + l.amount, 0);
  const totalBorrowed = data.lendBorrow.filter(l => l.type === "borrowed" && l.status === "active").reduce((s, l) => s + l.amount, 0);
  const balance = totalIncome - totalExpenses;

  if (!loaded) return (
    <div style={{ display: "flex", alignItems: "center", justifyContent: "center", height: "100vh", background: "#080b12", color: "#f0a500", fontFamily: "Outfit, sans-serif", fontSize: 22 }}>
      Loading…
    </div>
  );

  return (
    <>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700;800&family=DM+Mono:wght@400;500&display=swap');
        *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
        :root {
          --bg: #080b12;
          --bg2: #0f1320;
          --card: #131a26;
          --card2: #1a2235;
          --border: #1e2d45;
          --gold: #f0a500;
          --gold2: #ffc840;
          --green: #22c55e;
          --green2: #16a34a;
          --red: #ef4444;
          --red2: #b91c1c;
          --blue: #3b82f6;
          --blue2: #1d4ed8;
          --purple: #a855f7;
          --text: #e2e8f0;
          --muted: #6b7a99;
          --muted2: #374461;
          --radius: 16px;
          --radius-sm: 10px;
        }
        body { background: var(--bg); color: var(--text); font-family: 'Outfit', sans-serif; }
        button { font-family: 'Outfit', sans-serif; cursor: pointer; border: none; outline: none; }
        input, select, textarea { font-family: 'Outfit', sans-serif; }
        ::-webkit-scrollbar { width: 4px; }
        ::-webkit-scrollbar-track { background: var(--bg); }
        ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 4px; }
      `}</style>

      <div style={{ minHeight: "100vh", background: "var(--bg)", paddingBottom: 100 }}>
        {/* Header */}
        <div style={{ background: "linear-gradient(180deg, #0d1525 0%, var(--bg) 100%)", borderBottom: "1px solid var(--border)", position: "sticky", top: 0, zIndex: 100, backdropFilter: "blur(12px)" }}>
          <div style={{ maxWidth: 720, margin: "0 auto", padding: "18px 20px 0" }}>
            <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 18 }}>
              <div style={{ width: 36, height: 36, borderRadius: 10, background: "linear-gradient(135deg, var(--gold), #ff8c00)", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 18 }}>💰</div>
              <div>
                <div style={{ fontWeight: 800, fontSize: 17, letterSpacing: "-0.3px" }}>MoneyFlow</div>
                <div style={{ fontSize: 11, color: "var(--muted)", fontFamily: "DM Mono, monospace" }}>Personal Finance Tracker</div>
              </div>
            </div>
            <div style={{ display: "flex", gap: 4 }}>
              {[["dashboard", "📊", "Dashboard"], ["expenses", "💳", "Expenses"], ["lend", "🤝", "Lend / Borrow"], ["income", "💵", "Income"]].map(([key, icon, label]) => (
                <button key={key} onClick={() => setTab(key)} style={{ flex: 1, padding: "9px 4px", borderRadius: "10px 10px 0 0", background: tab === key ? "var(--card)" : "transparent", color: tab === key ? "var(--gold)" : "var(--muted)", fontWeight: tab === key ? 700 : 400, fontSize: 12, display: "flex", flexDirection: "column", alignItems: "center", gap: 2, transition: "all 0.2s", borderBottom: tab === key ? "2px solid var(--gold)" : "2px solid transparent" }}>
                  <span style={{ fontSize: 16 }}>{icon}</span>{label}
                </button>
              ))}
            </div>
          </div>
        </div>

        <div style={{ maxWidth: 720, margin: "0 auto", padding: "24px 16px" }}>
          {tab === "dashboard" && <Dashboard balance={balance} totalIncome={totalIncome} totalExpenses={totalExpenses} totalLent={totalLent} totalBorrowed={totalBorrowed} expenses={data.expenses} lendBorrow={data.lendBorrow} income={data.income} />}
          {tab === "expenses" && <ExpensesTab expenses={data.expenses} onAdd={() => setModal({ type: "addExpense" })} onAdjust={(e) => setModal({ type: "adjustExpense", payload: e })} onHistory={(e) => setModal({ type: "historyExpense", payload: e })} onDelete={deleteExpense} />}
          {tab === "lend" && <LendBorrowTab lendBorrow={data.lendBorrow} onAdd={() => setModal({ type: "addLB" })} onAdjust={(lb) => setModal({ type: "adjustLB", payload: lb })} onHistory={(lb) => setModal({ type: "historyLB", payload: lb })} onSettle={settleLendBorrow} onDelete={deleteLendBorrow} />}
          {tab === "income" && <IncomeTab income={data.income} onAdd={() => setModal({ type: "addIncome" })} onDelete={deleteIncome} />}
        </div>
      </div>

      {/* Modals */}
      {modal?.type === "addExpense" && <Modal title="Add Expense" onClose={() => setModal(null)}><AddExpenseForm onSave={addExpense} onCancel={() => setModal(null)} /></Modal>}
      {modal?.type === "adjustExpense" && <Modal title={`Adjust — ${modal.payload.name}`} onClose={() => setModal(null)}><AdjustForm item={modal.payload} onSave={(t, a, n) => adjustExpense(modal.payload.id, t, a, n)} onCancel={() => setModal(null)} /></Modal>}
      {modal?.type === "historyExpense" && <Modal title={`History — ${modal.payload.name}`} onClose={() => setModal(null)}><HistoryView history={modal.payload.history} currentAmount={modal.payload.amount} /></Modal>}
      {modal?.type === "addLB" && <Modal title="Add Lend / Borrow" onClose={() => setModal(null)}><AddLBForm onSave={addLendBorrow} onCancel={() => setModal(null)} /></Modal>}
      {modal?.type === "adjustLB" && <Modal title={`Adjust — ${modal.payload.person}`} onClose={() => setModal(null)}><AdjustForm item={modal.payload} onSave={(t, a, n) => adjustLendBorrow(modal.payload.id, t, a, n)} onCancel={() => setModal(null)} extraNote={modal.payload.type === "lent" ? "Adding means they paid back more; subtracting means partial repayment received." : "Adding means you borrowed more; subtracting means you repaid part."} /></Modal>}
      {modal?.type === "historyLB" && <Modal title={`History — ${modal.payload.person}`} onClose={() => setModal(null)}><HistoryView history={modal.payload.history} currentAmount={modal.payload.amount} /></Modal>}
      {modal?.type === "addIncome" && <Modal title="Add Income" onClose={() => setModal(null)}><AddIncomeForm onSave={addIncome} onCancel={() => setModal(null)} /></Modal>}
    </>
  );
}

// ─── Dashboard ─────────────────────────────────────────────────────────────────
function Dashboard({ balance, totalIncome, totalExpenses, totalLent, totalBorrowed, expenses, lendBorrow, income }) {
  const byCategory = EXPENSE_CATEGORIES.map(cat => ({ cat, total: expenses.filter(e => e.category === cat).reduce((s, e) => s + e.amount, 0) })).filter(c => c.total > 0).sort((a, b) => b.total - a.total);

  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 20 }}>
      {/* Balance card */}
      <div style={{ background: "linear-gradient(135deg, #1a2840 0%, #0f1a2e 100%)", border: "1px solid #2a3f60", borderRadius: 20, padding: "28px 24px", position: "relative", overflow: "hidden" }}>
        <div style={{ position: "absolute", top: -40, right: -40, width: 160, height: 160, borderRadius: "50%", background: "radial-gradient(circle, rgba(240,165,0,0.12) 0%, transparent 70%)" }} />
        <div style={{ fontSize: 12, color: "var(--muted)", fontWeight: 600, letterSpacing: 1, textTransform: "uppercase", marginBottom: 8 }}>Net Balance</div>
        <div style={{ fontSize: 42, fontWeight: 800, color: balance >= 0 ? "var(--gold)" : "var(--red)", fontFamily: "DM Mono, monospace", letterSpacing: "-1px", marginBottom: 20 }}>{formatCurrency(balance)}</div>
        <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 }}>
          <StatPill label="Total Income" value={formatCurrency(totalIncome)} color="var(--green)" icon="⬆" />
          <StatPill label="Total Expenses" value={formatCurrency(totalExpenses)} color="var(--red)" icon="⬇" />
        </div>
      </div>

      {/* Lend/Borrow overview */}
      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 }}>
        <Card color="#1a1f35" border="#2a3060">
          <div style={{ fontSize: 11, color: "var(--blue)", fontWeight: 700, letterSpacing: 1, textTransform: "uppercase" }}>💸 You Lent</div>
          <div style={{ fontSize: 26, fontWeight: 800, color: "var(--blue)", fontFamily: "DM Mono, monospace", marginTop: 6 }}>{formatCurrency(totalLent)}</div>
          <div style={{ fontSize: 12, color: "var(--muted)", marginTop: 4 }}>{lendBorrow.filter(l => l.type === "lent" && l.status === "active").length} active</div>
        </Card>
        <Card color="#1f1a35" border="#3a2060">
          <div style={{ fontSize: 11, color: "var(--purple)", fontWeight: 700, letterSpacing: 1, textTransform: "uppercase" }}>🤲 You Owe</div>
          <div style={{ fontSize: 26, fontWeight: 800, color: "var(--purple)", fontFamily: "DM Mono, monospace", marginTop: 6 }}>{formatCurrency(totalBorrowed)}</div>
          <div style={{ fontSize: 12, color: "var(--muted)", marginTop: 4 }}>{lendBorrow.filter(l => l.type === "borrowed" && l.status === "active").length} active</div>
        </Card>
      </div>

      {/* Spending by category */}
      {byCategory.length > 0 && (
        <Card>
          <div style={{ fontWeight: 700, fontSize: 15, marginBottom: 16, color: "var(--text)" }}>Spending by Category</div>
          <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
            {byCategory.map(({ cat, total }) => {
              const pct = totalExpenses > 0 ? (total / totalExpenses) * 100 : 0;
              return (
                <div key={cat}>
                  <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 5 }}>
                    <span style={{ fontSize: 13, color: "var(--text)" }}>{CATEGORY_ICONS[cat]} {cat}</span>
                    <span style={{ fontSize: 13, fontFamily: "DM Mono, monospace", color: "var(--gold)" }}>{formatCurrency(total)}</span>
                  </div>
                  <div style={{ height: 5, borderRadius: 4, background: "var(--border)" }}>
                    <div style={{ height: "100%", borderRadius: 4, background: "linear-gradient(90deg, var(--gold), #ff8c00)", width: `${pct}%`, transition: "width 0.6s ease" }} />
                  </div>
                </div>
              );
            })}
          </div>
        </Card>
      )}

      {/* Recent activity */}
      {income.length + expenses.length > 0 && (
        <Card>
          <div style={{ fontWeight: 700, fontSize: 15, marginBottom: 16 }}>Recent Activity</div>
          <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
            {[...income.map(i => ({ ...i, kind: "income" })), ...expenses.map(e => ({ ...e, kind: "expense" }))].sort((a, b) => new Date(b.date || b.createdAt) - new Date(a.date || a.createdAt)).slice(0, 6).map(item => (
              <div key={item.id} style={{ display: "flex", justifyContent: "space-between", alignItems: "center", padding: "10px 12px", background: "var(--bg2)", borderRadius: 10 }}>
                <div>
                  <div style={{ fontSize: 13, fontWeight: 600 }}>{item.kind === "income" ? item.source : item.name}</div>
                  <div style={{ fontSize: 11, color: "var(--muted)", marginTop: 2 }}>{item.kind === "income" ? "Income" : CATEGORY_ICONS[item.category] + " " + item.category}</div>
                </div>
                <div style={{ fontSize: 14, fontWeight: 700, fontFamily: "DM Mono, monospace", color: item.kind === "income" ? "var(--green)" : "var(--red)" }}>
                  {item.kind === "income" ? "+" : "-"}{formatCurrency(item.amount)}
                </div>
              </div>
            ))}
          </div>
        </Card>
      )}
    </div>
  );
}

// ─── Expenses Tab ──────────────────────────────────────────────────────────────
function ExpensesTab({ expenses, onAdd, onAdjust, onHistory, onDelete }) {
  const [filter, setFilter] = useState("All");
  const filtered = filter === "All" ? expenses : expenses.filter(e => e.category === filter);
  const usedCats = ["All", ...EXPENSE_CATEGORIES.filter(c => expenses.some(e => e.category === c))];

  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center" }}>
        <div>
          <div style={{ fontWeight: 800, fontSize: 20 }}>Expenses</div>
          <div style={{ fontSize: 13, color: "var(--muted)", fontFamily: "DM Mono, monospace" }}>{formatCurrency(expenses.reduce((s, e) => s + e.amount, 0))} total</div>
        </div>
        <Btn onClick={onAdd}>+ Add Expense</Btn>
      </div>

      <div style={{ display: "flex", gap: 6, overflowX: "auto", paddingBottom: 4 }}>
        {usedCats.map(c => (
          <button key={c} onClick={() => setFilter(c)} style={{ whiteSpace: "nowrap", padding: "6px 14px", borderRadius: 20, background: filter === c ? "var(--gold)" : "var(--card2)", color: filter === c ? "#000" : "var(--muted)", fontSize: 12, fontWeight: 600, transition: "all 0.2s", border: "1px solid " + (filter === c ? "var(--gold)" : "var(--border)") }}>
            {c !== "All" && CATEGORY_ICONS[c] + " "}{c}
          </button>
        ))}
      </div>

      {filtered.length === 0 ? <Empty text="No expenses yet. Add one!" /> : (
        <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
          {filtered.map(e => (
            <div key={e.id} style={{ background: "var(--card)", border: "1px solid var(--border)", borderRadius: "var(--radius)", padding: "16px 18px", transition: "border-color 0.2s" }}>
              <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start" }}>
                <div style={{ flex: 1 }}>
                  <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
                    <span style={{ fontSize: 20 }}>{CATEGORY_ICONS[e.category]}</span>
                    <div>
                      <div style={{ fontWeight: 700, fontSize: 15 }}>{e.name}</div>
                      <div style={{ fontSize: 11, color: "var(--muted)", marginTop: 1 }}>{e.category} · {formatDate(e.createdAt)}</div>
                    </div>
                  </div>
                  {e.note && <div style={{ fontSize: 12, color: "var(--muted)", marginTop: 8, fontStyle: "italic" }}>{e.note}</div>}
                </div>
                <div style={{ textAlign: "right" }}>
                  <div style={{ fontSize: 22, fontWeight: 800, color: "var(--red)", fontFamily: "DM Mono, monospace" }}>{formatCurrency(e.amount)}</div>
                  <div style={{ fontSize: 11, color: "var(--muted)" }}>{e.history.length} transaction{e.history.length !== 1 ? "s" : ""}</div>
                </div>
              </div>
              <div style={{ display: "flex", gap: 6, marginTop: 12 }}>
                <ActionBtn onClick={() => onAdjust(e)} color="var(--gold)">⚡ Adjust</ActionBtn>
                <ActionBtn onClick={() => onHistory(e)} color="var(--blue)">📋 History</ActionBtn>
                <ActionBtn onClick={() => onDelete(e.id)} color="var(--red)">🗑 Delete</ActionBtn>
              </div>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}

// ─── Lend/Borrow Tab ───────────────────────────────────────────────────────────
function LendBorrowTab({ lendBorrow, onAdd, onAdjust, onHistory, onSettle, onDelete }) {
  const [view, setView] = useState("active");
  const [lbFilter, setLbFilter] = useState("all");
  const filtered = lendBorrow.filter(lb => (view === "active" ? lb.status === "active" : lb.status === "settled") && (lbFilter === "all" || lb.type === lbFilter));

  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center" }}>
        <div>
          <div style={{ fontWeight: 800, fontSize: 20 }}>Lend / Borrow</div>
          <div style={{ fontSize: 13, color: "var(--muted)" }}>Track money you gave or received</div>
        </div>
        <Btn onClick={onAdd}>+ Add</Btn>
      </div>

      <div style={{ display: "flex", gap: 8 }}>
        {[["active", "Active"], ["settled", "Settled"]].map(([k, l]) => (
          <button key={k} onClick={() => setView(k)} style={{ flex: 1, padding: "8px", borderRadius: 10, background: view === k ? "var(--card2)" : "transparent", color: view === k ? "var(--text)" : "var(--muted)", fontWeight: view === k ? 700 : 400, fontSize: 13, border: "1px solid " + (view === k ? "var(--border)" : "transparent"), transition: "all 0.2s" }}>{l}</button>
        ))}
      </div>

      <div style={{ display: "flex", gap: 6 }}>
        {[["all", "All"], ["lent", "💸 I Lent"], ["borrowed", "🤲 I Owe"]].map(([k, l]) => (
          <button key={k} onClick={() => setLbFilter(k)} style={{ flex: 1, padding: "7px", borderRadius: 20, background: lbFilter === k ? (k === "lent" ? "var(--blue)" : k === "borrowed" ? "var(--purple)" : "var(--gold)") : "var(--card2)", color: lbFilter === k ? (k === "all" ? "#000" : "#fff") : "var(--muted)", fontSize: 12, fontWeight: 600, border: "1px solid var(--border)", transition: "all 0.2s" }}>{l}</button>
        ))}
      </div>

      {filtered.length === 0 ? <Empty text={`No ${view} records. ${view === "active" ? "Add one!" : ""}`} /> : (
        <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
          {filtered.map(lb => (
            <div key={lb.id} style={{ background: "var(--card)", border: `1px solid ${lb.type === "lent" ? "rgba(59,130,246,0.3)" : "rgba(168,85,247,0.3)"}`, borderRadius: "var(--radius)", padding: "16px 18px" }}>
              <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start" }}>
                <div>
                  <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
                    <span style={{ fontSize: 20 }}>{lb.type === "lent" ? "💸" : "🤲"}</span>
                    <div>
                      <div style={{ fontWeight: 700, fontSize: 15 }}>{lb.person}</div>
                      <div style={{ fontSize: 11, color: lb.type === "lent" ? "var(--blue)" : "var(--purple)", fontWeight: 700, textTransform: "uppercase", letterSpacing: 0.5, marginTop: 1 }}>{lb.type === "lent" ? "You Lent" : "You Borrowed"}</div>
                    </div>
                  </div>
                  {lb.note && <div style={{ fontSize: 12, color: "var(--muted)", marginTop: 8, fontStyle: "italic" }}>{lb.note}</div>}
                  <div style={{ fontSize: 11, color: "var(--muted)", marginTop: 4 }}>{formatDate(lb.createdAt)}</div>
                </div>
                <div style={{ textAlign: "right" }}>
                  <div style={{ fontSize: 22, fontWeight: 800, color: lb.type === "lent" ? "var(--blue)" : "var(--purple)", fontFamily: "DM Mono, monospace" }}>{formatCurrency(lb.amount)}</div>
                  <div style={{ display: "inline-block", fontSize: 10, fontWeight: 700, padding: "2px 8px", borderRadius: 20, marginTop: 4, background: lb.status === "settled" ? "rgba(34,197,94,0.15)" : "rgba(240,165,0,0.12)", color: lb.status === "settled" ? "var(--green)" : "var(--gold)" }}>{lb.status === "settled" ? "✓ Settled" : "⏳ Active"}</div>
                </div>
              </div>
              <div style={{ display: "flex", gap: 6, marginTop: 12, flexWrap: "wrap" }}>
                {lb.status === "active" && <ActionBtn onClick={() => onAdjust(lb)} color="var(--gold)">⚡ Adjust</ActionBtn>}
                <ActionBtn onClick={() => onHistory(lb)} color="var(--blue)">📋 History</ActionBtn>
                {lb.status === "active" && <ActionBtn onClick={() => onSettle(lb.id)} color="var(--green)">✓ Settle</ActionBtn>}
                <ActionBtn onClick={() => onDelete(lb.id)} color="var(--red)">🗑</ActionBtn>
              </div>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}

// ─── Income Tab ────────────────────────────────────────────────────────────────
function IncomeTab({ income, onAdd, onDelete }) {
  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center" }}>
        <div>
          <div style={{ fontWeight: 800, fontSize: 20 }}>Income</div>
          <div style={{ fontSize: 13, color: "var(--muted)", fontFamily: "DM Mono, monospace" }}>{formatCurrency(income.reduce((s, i) => s + i.amount, 0))} total</div>
        </div>
        <Btn onClick={onAdd}>+ Add Income</Btn>
      </div>
      {income.length === 0 ? <Empty text="No income entries yet." /> : (
        <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
          {income.map(i => (
            <div key={i.id} style={{ background: "var(--card)", border: "1px solid rgba(34,197,94,0.2)", borderRadius: "var(--radius)", padding: "16px 18px", display: "flex", justifyContent: "space-between", alignItems: "center" }}>
              <div>
                <div style={{ fontWeight: 700, fontSize: 15 }}>💵 {i.source}</div>
                {i.note && <div style={{ fontSize: 12, color: "var(--muted)", marginTop: 3, fontStyle: "italic" }}>{i.note}</div>}
                <div style={{ fontSize: 11, color: "var(--muted)", marginTop: 4 }}>{formatDate(i.date)}</div>
              </div>
              <div style={{ display: "flex", flexDirection: "column", alignItems: "flex-end", gap: 8 }}>
                <div style={{ fontSize: 22, fontWeight: 800, color: "var(--green)", fontFamily: "DM Mono, monospace" }}>+{formatCurrency(i.amount)}</div>
                <ActionBtn onClick={() => onDelete(i.id)} color="var(--red)">🗑 Delete</ActionBtn>
              </div>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}

// ─── Forms ─────────────────────────────────────────────────────────────────────
function AddExpenseForm({ onSave, onCancel }) {
  const [name, setName] = useState(""); const [cat, setCat] = useState("Other"); const [amt, setAmt] = useState(""); const [note, setNote] = useState("");
  return (
    <FormLayout onSubmit={() => name && amt > 0 && onSave(name, cat, amt, note)} onCancel={onCancel} label="Add Expense">
      <Field label="Name"><input style={inputStyle} placeholder="e.g. Rent, Netflix..." value={name} onChange={e => setName(e.target.value)} /></Field>
      <Field label="Category"><select style={inputStyle} value={cat} onChange={e => setCat(e.target.value)}>{EXPENSE_CATEGORIES.map(c => <option key={c}>{c}</option>)}</select></Field>
      <Field label="Amount ($)"><input style={inputStyle} type="number" placeholder="0.00" min="0" step="0.01" value={amt} onChange={e => setAmt(e.target.value)} /></Field>
      <Field label="Note (optional)"><input style={inputStyle} placeholder="Any details..." value={note} onChange={e => setNote(e.target.value)} /></Field>
    </FormLayout>
  );
}

function AddLBForm({ onSave, onCancel }) {
  const [person, setPerson] = useState(""); const [type, setType] = useState("lent"); const [amt, setAmt] = useState(""); const [note, setNote] = useState("");
  return (
    <FormLayout onSubmit={() => person && amt > 0 && onSave(person, type, amt, note)} onCancel={onCancel} label="Add Record">
      <Field label="Person's Name"><input style={inputStyle} placeholder="e.g. John, Mom..." value={person} onChange={e => setPerson(e.target.value)} /></Field>
      <Field label="Type">
        <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 8 }}>
          {[["lent", "💸 I Lent"], ["borrowed", "🤲 I Borrowed"]].map(([k, l]) => (
            <button key={k} type="button" onClick={() => setType(k)} style={{ padding: "10px", borderRadius: 10, background: type === k ? (k === "lent" ? "rgba(59,130,246,0.2)" : "rgba(168,85,247,0.2)") : "var(--bg2)", border: "1px solid " + (type === k ? (k === "lent" ? "var(--blue)" : "var(--purple)") : "var(--border)"), color: type === k ? (k === "lent" ? "var(--blue)" : "var(--purple)") : "var(--muted)", fontWeight: 600, fontSize: 13, transition: "all 0.2s" }}>{l}</button>
          ))}
        </div>
      </Field>
      <Field label="Amount ($)"><input style={inputStyle} type="number" placeholder="0.00" min="0" step="0.01" value={amt} onChange={e => setAmt(e.target.value)} /></Field>
      <Field label="Note (optional)"><input style={inputStyle} placeholder="Reason, purpose..." value={note} onChange={e => setNote(e.target.value)} /></Field>
    </FormLayout>
  );
}

function AdjustForm({ item, onSave, onCancel, extraNote }) {
  const [type, setType] = useState("subtract"); const [amt, setAmt] = useState(""); const [note, setNote] = useState("");
  return (
    <div>
      <div style={{ background: "var(--bg2)", borderRadius: 12, padding: "12px 16px", marginBottom: 16, display: "flex", justifyContent: "space-between" }}>
        <span style={{ color: "var(--muted)", fontSize: 13 }}>Current balance</span>
        <span style={{ fontFamily: "DM Mono, monospace", fontWeight: 700, fontSize: 15, color: "var(--gold)" }}>{formatCurrency(item.amount)}</span>
      </div>
      {extraNote && <div style={{ fontSize: 12, color: "var(--muted)", marginBottom: 12, fontStyle: "italic", padding: "0 4px" }}>{extraNote}</div>}
      <FormLayout onSubmit={() => amt > 0 && onSave(type, amt, note)} onCancel={onCancel} label="Apply">
        <Field label="Action">
          <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 8 }}>
            {[["subtract", "➖ Subtract"], ["add", "➕ Add"]].map(([k, l]) => (
              <button key={k} type="button" onClick={() => setType(k)} style={{ padding: "10px", borderRadius: 10, background: type === k ? (k === "add" ? "rgba(34,197,94,0.15)" : "rgba(239,68,68,0.15)") : "var(--bg2)", border: "1px solid " + (type === k ? (k === "add" ? "var(--green)" : "var(--red)") : "var(--border)"), color: type === k ? (k === "add" ? "var(--green)" : "var(--red)") : "var(--muted)", fontWeight: 600, fontSize: 13, transition: "all 0.2s" }}>{l}</button>
            ))}
          </div>
        </Field>
        <Field label="Amount ($)">
          <input style={inputStyle} type="number" placeholder="0.00" min="0" step="0.01" value={amt} onChange={e => setAmt(e.target.value)} />
          {amt && <div style={{ fontSize: 12, color: "var(--muted)", marginTop: 6 }}>New balance → <span style={{ color: "var(--gold)", fontFamily: "DM Mono, monospace" }}>{formatCurrency(type === "add" ? item.amount + parseFloat(amt || 0) : Math.max(0, item.amount - parseFloat(amt || 0)))}</span></div>}
        </Field>
        <Field label="Note (optional)"><input style={inputStyle} placeholder="Reason for adjustment..." value={note} onChange={e => setNote(e.target.value)} /></Field>
      </FormLayout>
    </div>
  );
}

function AddIncomeForm({ onSave, onCancel }) {
  const [source, setSource] = useState(""); const [amt, setAmt] = useState(""); const [note, setNote] = useState("");
  return (
    <FormLayout onSubmit={() => source && amt > 0 && onSave(source, amt, note)} onCancel={onCancel} label="Add Income">
      <Field label="Source"><input style={inputStyle} placeholder="e.g. Salary, Freelance..." value={source} onChange={e => setSource(e.target.value)} /></Field>
      <Field label="Amount ($)"><input style={inputStyle} type="number" placeholder="0.00" min="0" step="0.01" value={amt} onChange={e => setAmt(e.target.value)} /></Field>
      <Field label="Note (optional)"><input style={inputStyle} placeholder="Any details..." value={note} onChange={e => setNote(e.target.value)} /></Field>
    </FormLayout>
  );
}

// ─── History View ──────────────────────────────────────────────────────────────
function HistoryView({ history, currentAmount }) {
  const typeConfig = { initial: { label: "Created", color: "var(--muted)", icon: "📌" }, add: { label: "Added", color: "var(--green)", icon: "➕" }, subtract: { label: "Subtracted", color: "var(--red)", icon: "➖" }, settled: { label: "Settled", color: "var(--green)", icon: "✓" } };
  return (
    <div>
      <div style={{ background: "var(--bg2)", borderRadius: 12, padding: "12px 16px", marginBottom: 16, display: "flex", justifyContent: "space-between" }}>
        <span style={{ color: "var(--muted)", fontSize: 13 }}>Current balance</span>
        <span style={{ fontFamily: "DM Mono, monospace", fontWeight: 700, fontSize: 15, color: "var(--gold)" }}>{formatCurrency(currentAmount)}</span>
      </div>
      <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
        {history.map((h, i) => {
          const cfg = typeConfig[h.type] || typeConfig.add;
          return (
            <div key={h.id} style={{ background: "var(--bg2)", borderRadius: 12, padding: "12px 14px", borderLeft: `3px solid ${cfg.color}`, position: "relative" }}>
              {i < history.length - 1 && <div style={{ position: "absolute", left: -1, bottom: -9, width: 1, height: 10, background: "var(--border)" }} />}
              <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start" }}>
                <div style={{ display: "flex", gap: 8, alignItems: "center" }}>
                  <span style={{ fontSize: 16 }}>{cfg.icon}</span>
                  <div>
                    <div style={{ fontSize: 13, fontWeight: 600, color: cfg.color }}>{cfg.label}</div>
                    {h.note && <div style={{ fontSize: 12, color: "var(--muted)", marginTop: 2 }}>{h.note}</div>}
                    <div style={{ fontSize: 11, color: "var(--muted)", marginTop: 3, fontFamily: "DM Mono, monospace" }}>{formatDate(h.date)}</div>
                  </div>
                </div>
                <div style={{ fontFamily: "DM Mono, monospace", fontWeight: 700, fontSize: 15, color: cfg.color }}>{h.type === "subtract" || h.type === "settled" ? "-" : "+"}{formatCurrency(h.amount)}</div>
              </div>
            </div>
          );
        })}
      </div>
    </div>
  );
}

// ─── Shared UI components ──────────────────────────────────────────────────────
const inputStyle = { width: "100%", background: "var(--bg2)", border: "1px solid var(--border)", borderRadius: 10, padding: "11px 14px", color: "var(--text)", fontSize: 14, outline: "none", transition: "border-color 0.2s" };

function Field({ label, children }) {
  return <div style={{ display: "flex", flexDirection: "column", gap: 6 }}><label style={{ fontSize: 12, color: "var(--muted)", fontWeight: 600, letterSpacing: 0.5, textTransform: "uppercase" }}>{label}</label>{children}</div>;
}

function FormLayout({ onSubmit, onCancel, label, children }) {
  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 14 }}>
      {children}
      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 10, marginTop: 4 }}>
        <button onClick={onCancel} style={{ padding: "12px", borderRadius: 12, background: "var(--card2)", color: "var(--muted)", fontWeight: 600, fontSize: 14 }}>Cancel</button>
        <button onClick={onSubmit} style={{ padding: "12px", borderRadius: 12, background: "var(--gold)", color: "#000", fontWeight: 700, fontSize: 14 }}>{label}</button>
      </div>
    </div>
  );
}

function Modal({ title, children, onClose }) {
  return (
    <div style={{ position: "fixed", inset: 0, background: "rgba(0,0,0,0.75)", display: "flex", alignItems: "flex-end", justifyContent: "center", zIndex: 1000, backdropFilter: "blur(4px)" }} onClick={e => e.target === e.currentTarget && onClose()}>
      <div style={{ background: "var(--card)", borderRadius: "24px 24px 0 0", padding: "24px 20px 32px", width: "100%", maxWidth: 720, maxHeight: "85vh", overflowY: "auto", animation: "slideUp 0.25s ease" }}>
        <style>{`@keyframes slideUp { from { transform: translateY(40px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }`}</style>
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20 }}>
          <div style={{ fontWeight: 800, fontSize: 18 }}>{title}</div>
          <button onClick={onClose} style={{ width: 32, height: 32, borderRadius: "50%", background: "var(--card2)", color: "var(--muted)", fontSize: 16, display: "flex", alignItems: "center", justifyContent: "center" }}>✕</button>
        </div>
        {children}
      </div>
    </div>
  );
}

function Card({ children, color, border }) {
  return <div style={{ background: color || "var(--card)", border: `1px solid ${border || "var(--border)"}`, borderRadius: "var(--radius)", padding: "18px 20px" }}>{children}</div>;
}

function StatPill({ label, value, color, icon }) {
  return (
    <div style={{ background: "rgba(255,255,255,0.04)", borderRadius: 12, padding: "12px 14px" }}>
      <div style={{ fontSize: 11, color: "var(--muted)", marginBottom: 4 }}>{icon} {label}</div>
      <div style={{ fontFamily: "DM Mono, monospace", fontWeight: 700, fontSize: 16, color }}>{value}</div>
    </div>
  );
}

function Btn({ children, onClick }) {
  return <button onClick={onClick} style={{ padding: "10px 18px", borderRadius: 12, background: "var(--gold)", color: "#000", fontWeight: 700, fontSize: 13, transition: "opacity 0.2s" }}>{children}</button>;
}

function ActionBtn({ children, onClick, color }) {
  return <button onClick={onClick} style={{ padding: "6px 12px", borderRadius: 8, background: `${color}18`, color, fontSize: 12, fontWeight: 600, border: `1px solid ${color}30`, transition: "all 0.15s" }}>{children}</button>;
}

function Empty({ text }) {
  return <div style={{ textAlign: "center", padding: "48px 20px", color: "var(--muted)", fontSize: 14 }}><div style={{ fontSize: 40, marginBottom: 12 }}>📭</div>{text}</div>;
}
