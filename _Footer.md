## Алгоритм пирамидальной сортировки:

* Создание нового узла в конце кучи.
* Присвоить новое значение узла.
* Сравните значение этого дочернего узла с его родителем.
* Если значение родителя меньше, чем у ребенка, а затем поменять их местами.
* Повторите шаг 3 до 4 кучного свойство не выполняется.


## Сложность алгоритма 

Доказная оценка худшего случая O(n*log n).
Из-за сложности алгоритма выигрыш получается только на больших n.

## Визуальное отображение

![image](https://user-images.githubusercontent.com/94630637/180085780-07d37676-3ded-4fe4-9d05-117ac4cbd1df.png)
![image](https://user-images.githubusercontent.com/94630637/180086385-dd3ccc2a-41d5-4781-8fd8-b4ef4dda8604.png)
![image](https://user-images.githubusercontent.com/94630637/180086446-70fbd3aa-90a9-4338-b61f-1efafcf06342.png)
![image](https://user-images.githubusercontent.com/94630637/180086503-c74eb567-5498-4e20-a059-c889d33a1c9f.png)
![image](https://user-images.githubusercontent.com/94630637/180086551-7574847f-08d9-46d3-8468-bea1ccc42f76.png)
![image](https://user-images.githubusercontent.com/94630637/180086650-e59dfc05-12a3-4aaf-9169-77e4052601b9.png)
![image](https://user-images.githubusercontent.com/94630637/180086697-a348b309-58a6-4317-b953-2e5b3c684c46.png)
![image](https://user-images.githubusercontent.com/94630637/180086796-25fad979-6bf8-4819-9cc6-3247e956b454.png)
![image](https://user-images.githubusercontent.com/94630637/180086880-2b1a3fb7-6178-4d22-ad62-471912443233.png)
![image](https://user-images.githubusercontent.com/94630637/180086956-ba114f7c-08fa-425a-8f5a-21f45c901bcc.png)


## Реализация пирамидальной сортировки на Java

public class HeapSort
{
    public void sort(int arr[])
    {
        int n = arr.length;

        // Построение кучи (перегруппируем массив)
        for (int i = n / 2 - 1; i >= 0; i--)
            heapify(arr, n, i);

        // Один за другим извлекаем элементы из кучи   
        for (int i=n-1; i>=0; i--)
        {
            // Перемещаем текущий корень в конец
            int temp = arr[0];
            arr[0] = arr[i];
            arr[i] = temp;

            // Вызываем процедуру heapify на уменьшенной куче
            heapify(arr, i, 0);
        }
    }

    // Процедура для преобразования в двоичную кучу поддерева с корневым узлом i, что является
// индексом в arr[]. n - размер кучи
     void heapify(int arr[], int n, int i)
    {
        int largest = i; // Инициализируем наибольший элемент как корень
        int l = 2*i + 1; // левый = 2*i + 1
        int r = 2*i + 2; // правый = 2*i + 2

           // Если левый дочерний элемент больше корня
        if (l < n && arr[l] > arr[largest])
            largest = l;

          // Если правый дочерний элемент больше, чем самый большой элемент на данный момент
        if (r < n && arr[r] > arr[largest])
            largest = r;
       // Если самый большой элемент не корень
        if (largest != i)
        {
            int swap = arr[i];
            arr[i] = arr[largest];
            arr[largest] = swap;

          // Рекурсивно преобразуем в двоичную кучу затронутое поддерево
            heapify(arr, n, largest);
        }
    }

    /* Вспомогательная функция для вывода на экран массива размера n */
    static void printArray(int arr[])
    {
        int n = arr.length;
        for (int i=0; i<n; ++i)
            System.out.print(arr[i]+" ");
        System.out.println();
    }

    // Управляющая программа
    public static void main(String args[])
    {
        int arr[] = {12, 11, 13, 5, 6, 7};
        int n = arr.length;

        HeapSort ob = new HeapSort();
        ob.sort(arr);

        System.out.println("Sorted array is");
        printArray(arr);
    }
}