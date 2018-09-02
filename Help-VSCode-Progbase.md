## Встановлення Visual Studio Code 

[Завантажити з офіційного сайту][code-download] і встановити через Ubuntu Software.

Програма буде доступна у терміналі за допомогою команди `code`.

## Встановлення розширень для роботи із мовою С

1. Запустіть програму і перейдіть до розширень (`Extensions`, `Ctrl+Shift+X`) і встановіть розширення C/C++, C/C++  CLang Command Adapter, СMake та CMake Tools
1. Перезавантажте програму
1. Зайдіть у `File->Preferences->Settings` і додайте у файл налаштувань (справа) рядок між наявних там фігурних дужок: `"clang.cflags": ["-std=c11", "-g", "-Wall", "-Werror"]`
1. Створіть папку проекту і перейдіть у неї в VSCode. 
1. Створіть у папці файл `main.c` із вмістом:
    ```c
    #include <stdio.h>
    
    int main() {
        puts("Success!");
        getchar();
        return 0;
    }
    ```
1. Зайдіть у `File->Preferences->Keyboard Shortcuts` і введіть у пошукове поле `Run Build Task` та встановіть клавішу цієї опції на значення `F7`
1. Нажміть `F7` і оберіть опцію створення налаштування для збірки програми, потім опцію `Others`. Створиться файл `tasks.json`, у який внесіть даний текст:
    ```json
    {
	    // See https://go.microsoft.com/fwlink/?LinkId=733558
	    // for the documentation about the tasks.json format
	    "version": "2.0.0",
	    "tasks": [
	        {
	            "label": "Build C",
	            "type": "shell",
	            "command": "gcc main.c -o a.out -g -Wall -Werror -std=c11",
	            "group": {
	                "kind": "build",
	                "isDefault": true
	            }
	        }
	    ]
	}
	```
1. Нажміть `F7` ще раз і у директорії проекту створиться файл `a.out`
1. Нажміть `F5` оберіть опцію, у якій є строка `C++`. У автоматично створеному файлі `launch.json` у строці `enter program name, for example ${workspaceRoot}/a.out` видаліть підстроку `enter program name, for example `.
1. Нажміть `F5` ще раз і відкриється нове вікно терміналу, у якому ви побачите вивід вашої програми.

[code-download]: https://code.visualstudio.com/docs/?dv=linux64_deb