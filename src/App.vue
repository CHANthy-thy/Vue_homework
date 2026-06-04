<script setup lang="ts">
import { ref, computed, watch } from "vue";
import StudentScoreTracking from './StudentScoreTracking.vue';

interface Transaction {
  id: number;
  desc: string;
  amount: number;
  type: "income" | "expense";
  date: string;
}

const savedData = localStorage.getItem("transactions");

const transactions = ref<Transaction[]>(
  savedData ? JSON.parse(savedData) : []
);

const description = ref("");
const amount = ref<number | null>(null);
const type = ref<"income" | "expense">("income");

const filterType = ref("all");
const budgetLimit = ref(1000);

const addTransaction = () => {
  if (!description.value || !amount.value) return;

  transactions.value.push({
    id: Date.now(),
    desc: description.value,
    amount: amount.value,
    type: type.value,
    date: new Date().toLocaleDateString(),
  });

  description.value = "";
  amount.value = null;
};

const deleteTransaction = (id: number) => {
  transactions.value = transactions.value.filter(
    (item) => item.id !== id
  );
};

const clearAll = () => {
  transactions.value = [];
};

const filteredTransactions = computed(() => {
  if (filterType.value === "all") {
    return transactions.value;
  }

  return transactions.value.filter(
    (item) => item.type === filterType.value
  );
});

const totalIncome = computed(() => {
  return transactions.value
    .filter((t) => t.type === "income")
    .reduce((sum, t) => sum + t.amount, 0);
});

const totalExpenses = computed(() => {
  return transactions.value
    .filter((t) => t.type === "expense")
    .reduce((sum, t) => sum + t.amount, 0);
});

const balance = computed(() => {
  return totalIncome.value - totalExpenses.value;
});

const isOverBudget = computed(() => {
  return totalExpenses.value > budgetLimit.value;
});

const expensePercentage = computed(() => {
  return Math.min(
    (totalExpenses.value / budgetLimit.value) * 100,
    100
  );
});

const categorySummary = computed(() => {
  return {
    income: totalIncome.value,
    expense: totalExpenses.value,
  };
});

const budgetStatus = computed(() => {
  return isOverBudget.value
    ? "Over Budget"
    : "Within Budget";
});

watch(
  transactions,
  (newValue) => {
    localStorage.setItem(
      "transactions",
      JSON.stringify(newValue)
    );
  },
  { deep: true }
);

watch(balance, (newBalance) => {
  if (newBalance < 0) {
    alert("Warning! Negative Balance");
  }
});

watch(isOverBudget, (status) => {
  if (status) {
    alert("Budget Limit Exceeded!");
  }
});
</script>

<template>
  <div class="container">
    <header class="page-header">
      <div>
        <span class="eyebrow">Personal Finance Tracker</span>
        <h1>Financial Overview</h1>
        <p>Manage your income, expenses, balance and budget with a clean and modern summary view.</p>
      </div>
    </header>

    <section class="overview-grid">
      <article class="overview-card income-card">
        <span>Total Income</span>
        <strong>${{ totalIncome }}</strong>
      </article>
      <article class="overview-card expense-card">
        <span>Total Expenses</span>
        <strong>${{ totalExpenses }}</strong>
      </article>
      <article class="overview-card balance-card">
        <span>Balance</span>
        <strong>${{ balance }}</strong>
      </article>
      <article class="overview-card budget-card">
        <span>Budget Status</span>
        <strong>{{ budgetStatus }}</strong>
      </article>
    </section>

    <StudentScoreTracking />

    <section class="content-grid">
      <section class="panel panel-form">
        <div class="panel-heading">
          <h2>Add Transaction</h2>
          <p>Enter a description, amount and type to track your spending.</p>
        </div>

        <div class="form-grid">
          <label class="field">
            <span>Description</span>
            <input v-model="description" placeholder="e.g. Salary, Rent, Groceries" />
          </label>

          <label class="field">
            <span>Amount</span>
            <input v-model="amount" type="number" placeholder="0.00" />
          </label>

          <label class="field">
            <span>Type</span>
            <select v-model="type">
              <option value="income">Income</option>
              <option value="expense">Expense</option>
            </select>
          </label>

          <button class="primary-button" @click="addTransaction">Add Transaction</button>
        </div>
      </section>

      <section class="panel panel-list">
        <div class="panel-heading row-heading">
          <div>
            <h2>Transactions</h2>
            <p>Review and manage recent financial activity.</p>
          </div>
          <label class="filter-label">
            Filter
            <select v-model="filterType">
              <option value="all">All</option>
              <option value="income">Income</option>
              <option value="expense">Expense</option>
            </select>
          </label>
        </div>

        <div class="progress-block">
          <div class="progress-track">
            <div class="progress-fill" :style="{ width: expensePercentage + '%' }"></div>
          </div>
          <div class="progress-meta">
            <span>Budget Used</span>
            <strong>{{ expensePercentage.toFixed(0) }}%</strong>
          </div>
        </div>

        <div class="summary-cards">
          <div class="summary-card">
            <span>Income</span>
            <strong>${{ categorySummary.income }}</strong>
          </div>
          <div class="summary-card">
            <span>Expense</span>
            <strong>${{ categorySummary.expense }}</strong>
          </div>
        </div>

        <div class="transaction-list">
          <div class="table-header">
            <span>Description</span>
            <span>Amount</span>
            <span>Type</span>
            <span>Date</span>
            <span>Action</span>
          </div>

          <div
            class="transaction-row"
            v-for="item in filteredTransactions"
            :key="item.id"
          >
            <span>{{ item.desc }}</span>
            <span :class="item.type">${{ item.amount }}</span>
            <span class="pill" :class="item.type">{{ item.type }}</span>
            <span>{{ item.date }}</span>
            <button class="delete-button" @click="deleteTransaction(item.id)">Delete</button>
          </div>
        </div>

        <button class="secondary-button" @click="clearAll">Clear All</button>
      </section>
    </section>
  </div>
</template>

<style scoped>
.container {
  max-width: 1080px;
  margin: 0 auto;
  padding: 28px 20px 36px;
  font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  color: #111827;
  background: #f8fafc;
}

.page-header {
  padding: 28px 32px;
  border-radius: 28px;
  background: linear-gradient(135deg, #ffffff 0%, #e2e8f0 100%);
  box-shadow: 0 20px 45px rgba(15, 23, 42, 0.08);
  margin-bottom: 24px;
}

.eyebrow {
  display: inline-flex;
  margin-bottom: 10px;
  font-size: 0.82rem;
  letter-spacing: 0.18em;
  color: #2563eb;
  text-transform: uppercase;
}

.page-header h1 {
  margin: 0 0 12px;
  font-size: clamp(2.1rem, 2.4vw, 3rem);
  line-height: 1.05;
}

.page-header p {
  margin: 0;
  color: #475569;
  max-width: 720px;
  line-height: 1.75;
}

.overview-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 18px;
  margin-bottom: 24px;
}

.overview-card {
  padding: 22px 20px;
  border-radius: 24px;
  background: #ffffff;
  box-shadow: 0 16px 32px rgba(15, 23, 42, 0.06);
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.overview-card span {
  font-size: 0.95rem;
  color: #64748b;
}

.overview-card strong {
  font-size: 1.95rem;
  color: #111827;
}

.income-card strong {
  color: #047857;
}

.expense-card strong {
  color: #b91c1c;
}

.balance-card strong {
  color: #1d4ed8;
}

.budget-card strong {
  color: #f97316;
}

.content-grid {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: 22px;
}

.panel {
  background: #ffffff;
  border-radius: 28px;
  padding: 26px;
  box-shadow: 0 20px 45px rgba(15, 23, 42, 0.06);
}

.panel-heading {
  margin-bottom: 22px;
}

.panel-heading h2 {
  margin: 0 0 8px;
  font-size: 1.4rem;
}

.panel-heading p {
  margin: 0;
  color: #475569;
  line-height: 1.7;
}

.row-heading {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 18px;
}

.form-grid {
  display: grid;
  gap: 16px;
}

.field {
  display: grid;
  gap: 8px;
  font-size: 0.95rem;
  color: #334155;
}

.field span {
  font-weight: 600;
}

input,
select {
  width: 100%;
  border: 1px solid #d1d5db;
  border-radius: 16px;
  padding: 14px 16px;
  background: #f8fafc;
  color: #111827;
  font-size: 1rem;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

input:focus,
select:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 4px rgba(59, 130, 246, 0.16);
}

.primary-button,
.secondary-button,
.delete-button {
  border: none;
  border-radius: 16px;
  padding: 14px 18px;
  font-weight: 700;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease, background-color 0.2s ease;
}

.primary-button {
  background: #2563eb;
  color: #ffffff;
  width: fit-content;
  min-width: 160px;
  box-shadow: 0 14px 30px rgba(37, 99, 235, 0.18);
}

.primary-button:hover {
  transform: translateY(-1px);
  background: #1d4ed8;
}

.filter-label {
  display: grid;
  gap: 8px;
  font-size: 0.95rem;
  color: #334155;
}

.filter-label select {
  width: 180px;
}

.progress-block {
  margin-bottom: 20px;
}

.progress-track {
  width: 100%;
  height: 14px;
  border-radius: 999px;
  overflow: hidden;
  background: #e2e8f0;
  box-shadow: inset 0 2px 6px rgba(15, 23, 42, 0.08);
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #f97316 0%, #fb923c 100%);
  width: 0;
  transition: width 0.7s ease;
}

.progress-meta {
  margin-top: 10px;
  display: flex;
  justify-content: space-between;
  gap: 16px;
  color: #475569;
  font-size: 0.95rem;
}

.summary-cards {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 14px;
  margin-bottom: 20px;
}

.summary-card {
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 20px;
  padding: 18px 16px;
}

.summary-card span {
  display: block;
  color: #64748b;
  margin-bottom: 8px;
}

.summary-card strong {
  display: block;
  font-size: 1.1rem;
  color: #111827;
}

.transaction-list {
  display: grid;
  gap: 12px;
}

.table-header,
.transaction-row {
  display: grid;
  grid-template-columns: 2.2fr 1fr 1fr 1fr auto;
  align-items: center;
  gap: 12px;
  padding: 14px 18px;
  border-radius: 18px;
}

.table-header {
  background: #eff6ff;
  color: #0f172a;
  font-size: 0.95rem;
  font-weight: 700;
}

.transaction-row {
  background: #ffffff;
  border: 1px solid #e5e7eb;
  box-shadow: 0 16px 25px rgba(15, 23, 42, 0.05);
}

.transaction-row:hover {
  transform: translateY(-1px);
}

.transaction-row span {
  color: #334155;
  font-size: 0.95rem;
}

.transaction-row span.income {
  color: #047857;
  font-weight: 700;
}

.transaction-row span.expense {
  color: #b91c1c;
  font-weight: 700;
}

.pill {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 8px 12px;
  border-radius: 999px;
  font-size: 0.82rem;
  font-weight: 700;
  text-transform: capitalize;
  background: rgba(37, 99, 235, 0.08);
  color: #1d4ed8;
}

.pill.expense {
  background: rgba(248, 113, 113, 0.16);
  color: #b91c1c;
}

.pill.income {
  background: rgba(16, 185, 129, 0.16);
  color: #047857;
}

.delete-button {
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  color: #111827;
  min-width: 96px;
}

.delete-button:hover {
  background: #fee2e2;
  border-color: #fecaca;
}

.secondary-button {
  width: 100%;
  margin-top: 20px;
  background: #f1f5f9;
  color: #111827;
}

.secondary-button:hover {
  background: #e2e8f0;
}

@media (max-width: 980px) {
  .overview-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .content-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 680px) {
  .page-header {
    padding: 24px 20px;
  }

  .overview-grid,
  .summary-cards {
    grid-template-columns: 1fr;
  }

  .row-heading {
    flex-direction: column;
    align-items: stretch;
  }

  .filter-label select {
    width: 100%;
  }

  .table-header,
  .transaction-row {
    grid-template-columns: 1fr;
    grid-template-rows: repeat(5, auto);
  }

  .table-header span:nth-child(1),
  .table-header span:nth-child(2),
  .table-header span:nth-child(3),
  .table-header span:nth-child(4),
  .table-header span:nth-child(5),
  .transaction-row span,
  .transaction-row button {
    width: 100%;
  }

  .transaction-row {
    gap: 10px;
  }
}
</style>
