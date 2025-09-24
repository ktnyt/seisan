<script lang="ts">
	interface Entry {
		id: number;
		name: string;
		amount: string;
	}

	interface Settlement {
		from: string;
		to: string;
		amount: number;
	}

	let entries = $state<Entry[]>([{ id: 0, name: '', amount: '' }]);
	let nextId = $state(1);

	function handleNameChange(index: number, value: string) {
		entries[index].name = value;
	}

	function handleAmountChange(index: number, value: string) {
		entries[index].amount = value;

		// 金額が入力されたら新しい行を追加
		if (value && index === entries.length - 1) {
			entries = [...entries, { id: nextId++, name: '', amount: '' }];
		}
	}

	function calculateSettlements(entries: Entry[]): Settlement[] {
		const validEntries = entries.filter(e => e.name && e.amount);
		if (validEntries.length === 0) return [];

		// 各人の支払い額を計算
		const payments: Record<string, number> = {};
		validEntries.forEach(entry => {
			const amount = parseInt(entry.amount || '0');
			payments[entry.name] = (payments[entry.name] || 0) + amount;
		});

		// 合計金額と一人当たりの金額を計算
		const total = Object.values(payments).reduce((sum, amount) => sum + amount, 0);
		const peopleCount = Object.keys(payments).length;
		const perPerson = Math.round(total / peopleCount);

		// 各人の差額を計算（プラスの人は受け取る、マイナスの人は支払う）
		const balances: Record<string, number> = {};
		Object.entries(payments).forEach(([name, paid]) => {
			balances[name] = paid - perPerson;
		});

		// 精算を計算
		const settlements: Settlement[] = [];
		const creditors = Object.entries(balances)
			.filter(([_, balance]) => balance > 0)
			.sort(([_, a], [__, b]) => b - a)
			.map(([name, balance]) => ({ name, balance }));

		const debtors = Object.entries(balances)
			.filter(([_, balance]) => balance < 0)
			.sort(([_, a], [__, b]) => a - b)
			.map(([name, balance]) => ({ name, balance: Math.abs(balance) }));

		// 債務者から債権者への支払いを計算
		let creditorIndex = 0;
		let debtorIndex = 0;

		while (creditorIndex < creditors.length && debtorIndex < debtors.length) {
			const creditor = creditors[creditorIndex];
			const debtor = debtors[debtorIndex];

			const amount = Math.min(creditor.balance, debtor.balance);

			if (amount > 0) {
				settlements.push({
					from: debtor.name,
					to: creditor.name,
					amount
				});
			}

			creditor.balance -= amount;
			debtor.balance -= amount;

			if (creditor.balance === 0) creditorIndex++;
			if (debtor.balance === 0) debtorIndex++;
		}

		return settlements;
	}

	const settlements = $derived(calculateSettlements(entries));
</script>

<div class="min-h-screen bg-gray-50 p-8">
	<div class="max-w-2xl mx-auto">
		<h1 class="text-2xl font-bold mb-6 text-gray-800">精算リスト</h1>

		<div class="space-y-3">
			{#each entries as entry, index (entry.id)}
				<div class="flex gap-3 items-center">
					<input
						type="text"
						placeholder="名前"
						value={entry.name}
						oninput={(e) => handleNameChange(index, e.currentTarget.value)}
						class="px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
					/>

					{#if entry.name}
						<input
							type="number"
							placeholder="金額"
							value={entry.amount}
							oninput={(e) => handleAmountChange(index, e.currentTarget.value)}
							class="px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
						/>
					{/if}
				</div>
			{/each}
		</div>

		{#if entries.filter(e => e.name && e.amount).length > 0}
			<div class="mt-8 p-4 bg-white rounded-lg shadow">
				<h2 class="font-semibold text-gray-700 mb-3">入力済みデータ</h2>
				<div class="space-y-2">
					{#each entries.filter(e => e.name && e.amount) as entry}
						<div class="flex justify-between text-sm">
							<span class="text-gray-600">{entry.name}</span>
							<span class="font-medium">¥{parseInt(entry.amount || '0').toLocaleString()}</span>
						</div>
					{/each}
				</div>
				{#if entries.filter(e => e.name && e.amount).length > 1}
					<div class="mt-3 pt-3 border-t border-gray-200">
						<div class="flex justify-between font-semibold">
							<span>合計</span>
							<span>
								¥{entries
									.filter(e => e.name && e.amount)
									.reduce((sum, e) => sum + parseInt(e.amount || '0'), 0)
									.toLocaleString()}
							</span>
						</div>
						<div class="flex justify-between text-sm text-gray-600 mt-1">
							<span>一人当たり</span>
							<span>
								¥{Math.round(
									entries
										.filter(e => e.name && e.amount)
										.reduce((sum, e) => sum + parseInt(e.amount || '0'), 0) /
									[...new Set(entries.filter(e => e.name && e.amount).map(e => e.name))].length
								).toLocaleString()}
							</span>
						</div>
					</div>
				{/if}
			</div>

			{#if settlements.length > 0}
				<div class="mt-6 p-4 bg-blue-50 rounded-lg shadow">
					<h2 class="font-semibold text-blue-900 mb-3">精算内容</h2>
					<div class="space-y-3">
						{#each settlements as settlement}
							<div class="flex items-center gap-2 bg-white px-4 py-3 rounded-md">
								<span class="text-gray-700 font-medium">{settlement.from}</span>
								<svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7l5 5m0 0l-5 5m5-5H6"></path>
								</svg>
								<span class="text-gray-700 font-medium">{settlement.to}</span>
								<span class="ml-auto font-bold text-blue-600">
									¥{settlement.amount.toLocaleString()}
								</span>
							</div>
						{/each}
					</div>
					{#if settlements.length === 0 && entries.filter(e => e.name && e.amount).length > 1}
						<div class="text-center text-gray-600 py-3">
							精算の必要はありません
						</div>
					{/if}
				</div>
			{/if}
		{/if}
	</div>
</div>
