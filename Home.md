Функция вывода результата функций process1 и process2 ******printProcess****** принимает на вход 5 аргументов: параметр ввода(check), параметр выбора(choice), средний балл (srbal), количества студентов нетроешников(studs) и номер студента(number).
 ``` haxe
void printProcess(int check, int choice, float srbal, int studs, int number)
{
	switch (check) {
	case 0:
		cout << "Вы не ввели массив." << endl;
		system("pause");
		system("cls");
		break;

	case 1:
		cout << "Вы не обработали массив." << endl;
		system("pause");
		system("cls");
		
		break;
	case 2:
		if (choice == 1) cout << "Cреднйи бал " << number << "-ого ученика равен:" << srbal << endl;
		else if (choice == 2) cout << "Количество студентов без троек равно: " << studs << endl;
		system("pause");
		system("cls");
		check = 1;
		
	}
}