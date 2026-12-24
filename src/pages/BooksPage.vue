<script setup>
import { ref } from "vue";
import { useQuasar } from "quasar";
import { useLocalStorage } from "@/composables/useLocalStorage";

const $q = useQuasar();

const books = useLocalStorage("books", [
	{
		id: 1,
		title: "Мастер и Маргарита",
		genre: "Роман",
		pages: 480,
		read: true,
	},
	{
		id: 2,
		title: "Преступление и наказание",
		genre: "Классика",
		pages: 672,
		read: false,
	},
	{
		id: 3,
		title: "Гарри Поттер",
		genre: "Фэнтези",
		pages: 432,
		read: false,
	},
]);

const search = ref("");
const showDialog = ref(false);

const newBook = ref({
	title: "",
	genre: "",
	pages: "",
});

const columns = [
	{
		name: "title",
		label: "Название",
		field: "title",
		align: "left",
	},
	{
		name: "genre",
		label: "Жанр",
		field: "genre",
		align: "left",
	},
	{
		name: "pages",
		label: "Страниц",
		field: "pages",
		align: "left",
	},
	{
		name: "read",
		label: "Прочитана",
		field: "read",
		align: "center",
	},
	{
		name: "actions",
		label: "Действия",
		field: "actions",
		align: "center",
	},
];

const titleRules = [
	(val) =>
		(val && val.trim().length >= 2) ||
		"Введите название книги (минимум 2 символа)",
];

const genreRules = [
	(val) =>
		(val && val.trim().length >= 2) || "Введите жанр (минимум 2 символа)",
];

const pagesRules = [
	(val) =>
		(val !== "" &&
			val !== null &&
			Number.isInteger(Number(val)) &&
			Number(val) > 0) ||
		"Введите положительное количество страниц",
];

function addBook() {
	books.value.push({
		id: Date.now(),
		title: newBook.value.title.trim(),
		genre: newBook.value.genre.trim(),
		pages: Number(newBook.value.pages),
		read: false,
	});

	showDialog.value = false;

	newBook.value = {
		title: "",
		genre: "",
		pages: "",
	};

	$q.notify({
		type: "positive",
		message: "Книга добавлена",
	});
}

function deleteBook(book) {
	$q.dialog({
		title: "Подтверждение удаления",
		message: `Удалить книгу «${book.title}»?`,
		ok: {
			label: "Удалить",
			color: "negative",
		},
		cancel: {
			label: "Отмена",
			color: "primary",
			flat: true,
		},
		persistent: true,
	}).onOk(() => {
		books.value = books.value.filter((item) => item.id !== book.id);

		$q.notify({
			type: "positive",
			message: "Книга удалена",
		});
	});
}
</script>

<template>
	<div class="q-pa-md">
		<div class="text-h5 q-mb-md">Каталог книг</div>

		<q-btn
			label="Добавить книгу"
			color="primary"
			class="q-mb-md"
			@click="showDialog = true"
		/>

		<q-input
			v-model="search"
			label="Поиск книг"
			outlined
			dense
			class="q-mb-md"
		/>

		<q-table :rows="books" :columns="columns" row-key="id" :filter="search">
			<template v-slot:body-cell-read="props">
				<q-td :props="props" class="text-center">
					<q-checkbox v-model="props.row.read" />
				</q-td>
			</template>

			<template v-slot:body-cell-actions="props">
				<q-td :props="props" class="text-center">
					<q-btn
						icon="delete"
						color="negative"
						flat
						round
						dense
						@click="deleteBook(props.row)"
					/>
				</q-td>
			</template>
		</q-table>

		<q-dialog v-model="showDialog">
			<q-card style="min-width: 350px">
				<q-card-section>
					<div class="text-h6">Новая книга</div>
				</q-card-section>

				<q-form @submit="addBook">
					<q-card-section class="q-gutter-md">
						<q-input
							v-model="newBook.title"
							label="Название"
							outlined
							:rules="titleRules"
						/>

						<q-input
							v-model="newBook.genre"
							label="Жанр"
							outlined
							:rules="genreRules"
						/>

						<q-input
							v-model="newBook.pages"
							label="Количество страниц"
							type="number"
							outlined
							:rules="pagesRules"
						/>
					</q-card-section>

					<q-card-actions align="right">
						<q-btn flat label="Отмена" v-close-popup />

						<q-btn color="primary" label="Добавить" type="submit" />
					</q-card-actions>
				</q-form>
			</q-card>
		</q-dialog>
	</div>
</template>
