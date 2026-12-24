<script setup>
import { ref, computed } from "vue";
import { useQuasar } from "quasar";
import { useLocalStorage } from "../composables/useLocalStorage";
import { PASS_GRADE } from "../constants";
import StudentDialog from "../components/StudentDialog.vue";

const $q = useQuasar();

const students = useLocalStorage("students", [
	{ id: 1, name: "Ali", grade: 80, group: "A1", added: "2026-01-15" },
	{ id: 2, name: "Sara", grade: 90, group: "A2", added: "2026-01-20" },
	{ id: 3, name: "Omar", grade: 55, group: "A1", added: "2026-02-01" },
	{ id: 4, name: "John", grade: 75, group: "B1", added: "2026-02-10" },
	{ id: 5, name: "Anna", grade: 95, group: "A2", added: "2026-02-15" },
]);

/* ---------- таблица ---------- */
const columns = [
	{ name: "name", label: "Имя", field: "name", align: "left", sortable: true },
	{
		name: "grade",
		label: "Оценка",
		field: "grade",
		align: "center",
		sortable: true,
	},
	{
		name: "group",
		label: "Группа",
		field: "group",
		align: "center",
		sortable: true,
	},
	{
		name: "added",
		label: "Добавлен",
		field: "added",
		align: "center",
		format: (val) => {
			if (!val) return "";
			const [year, month, day] = val.split("-");
			return `${day}.${month}.${year}`;
		},
	},
	{
		name: "status",
		label: "Статус",
		field: (row) => (row.grade >= PASS_GRADE ? "Сдал" : "Не сдал"),
		align: "center",
	},
	{ name: "actions", label: "Действия", field: "actions", align: "right" },
];

const filter = ref("");
const selected = ref([]);
const pagination = ref({
	sortBy: "grade",
	descending: true,
	page: 1,
	rowsPerPage: 5,
});

const average = computed(() => {
	if (students.value.length === 0) return 0;
	const sum = students.value.reduce((acc, s) => acc + s.grade, 0);
	return Math.round(sum / students.value.length);
});

/* ---------- окно добавления и редактирования ---------- */
const dialogOpen = ref(false);
const editing = ref(null);

function openAdd() {
	editing.value = null;
	dialogOpen.value = true;
}

function openEdit(row) {
	editing.value = row;
	dialogOpen.value = true;
}

function onSave({ name, grade }) {
	if (editing.value) {
		editing.value.name = name;
		editing.value.grade = grade;
		$q.notify({ type: "positive", message: "Данные сохранены" });
	} else {
		const nextId = students.value.reduce((m, s) => Math.max(m, s.id), 0) + 1;
		students.value.push({ id: nextId, name, grade });
		$q.notify({ type: "positive", message: `Студент ${name} добавлен` });
	}
}

/* ---------- удаление с подтверждением ---------- */
function confirmDelete(row) {
	$q.dialog({
		title: "Удаление",
		message: `Удалить студента ${row.name}?`,
		cancel: "Отмена",
		ok: { label: "Удалить", color: "negative" },
		persistent: true,
	}).onOk(() => {
		students.value = students.value.filter((s) => s.id !== row.id);
		selected.value = selected.value.filter((s) => s.id !== row.id);
		$q.notify({ type: "info", message: "Студент удалён" });
	});
}

function confirmDeleteSelected() {
	const ids = selected.value.map((s) => s.id);
	$q.dialog({
		title: "Удаление",
		message: `Удалить выбранных студентов (${ids.length})?`,
		cancel: "Отмена",
		ok: { label: "Удалить", color: "negative" },
		persistent: true,
	}).onOk(() => {
		students.value = students.value.filter((s) => !ids.includes(s.id));
		selected.value = [];
		$q.notify({ type: "info", message: `Удалено: ${ids.length}` });
	});
}

function changeGrade(row) {
	$q.dialog({
		prompt: {
			model: String(row.grade),
			type: "number",
		},
		cancel: true,
	}).onOk((value) => {
		const grade = Number(value);

		if (value === "" || !Number.isFinite(grade) || grade < 0 || grade > 100) {
			$q.notify({
				type: "negative",
				message: "Некорректная оценка",
			});
		} else {
			row.grade = grade;

			$q.notify({
				type: "positive",
				message: "Оценка изменена",
			});
		}
	});
}
</script>

<template>
	<q-page padding>
		<div class="row items-center q-mb-md">
			<div class="text-h5">Студенты</div>
			<q-space />
			<q-badge color="primary" class="q-pa-sm">
				Средний балл: {{ average }}
			</q-badge>
		</div>

		<q-table
			title="Список студентов"
			:rows="students"
			:columns="columns"
			row-key="id"
			:filter="filter"
			v-model:pagination="pagination"
			:rows-per-page-options="[5, 10, 20]"
			selection="multiple"
			v-model:selected="selected"
			no-data-label="Студентов нет"
			flat
			bordered
		>
			<template #top-right>
				<q-btn
					v-if="selected.length"
					color="negative"
					flat
					icon="delete"
					:label="`Удалить (${selected.length})`"
					class="q-mr-sm"
					@click="confirmDeleteSelected"
				/>
				<q-input
					v-model="filter"
					dense
					outlined
					debounce="300"
					placeholder="Поиск"
					class="q-mr-sm"
				>
					<template #append>
						<q-icon name="search" />
					</template>
				</q-input>
				<q-btn color="primary" icon="add" label="Добавить" @click="openAdd" />
			</template>

			<template #body-cell-grade="props">
				<q-td :props="props">
					<q-badge
						:color="props.row.grade >= PASS_GRADE ? 'positive' : 'negative'"
						:label="props.row.grade"
					/>
				</q-td>
			</template>

			<template #body-cell-actions="props">
				<q-td :props="props">
					<q-btn
						flat
						round
						dense
						color="primary"
						icon="edit"
						@click="openEdit(props.row)"
					/>
					<q-btn
						flat
						round
						dense
						color="warning"
						icon="grade"
						@click="changeGrade(props.row)"
					/>
					<q-btn
						flat
						round
						dense
						color="negative"
						icon="delete"
						@click="confirmDelete(props.row)"
					/>
				</q-td>
			</template>
		</q-table>

		<StudentDialog v-model="dialogOpen" :student="editing" @save="onSave" />
	</q-page>
</template>
