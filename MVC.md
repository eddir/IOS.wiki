MVC - способ построения архитектуры пользовательского приложения. В сети много всего написано об этом. Я бы порекомендовал прочитать хотя-бы одну статью на эту тему прежде, чем продолжить, например [эту](https://github.com/codedokode/pasta/blob/master/arch/mvc.md).

# 2 способа реализации MVC
В ИОСе можно оперировать MVC по-разному - пассивно и активно. При пассивном подходе создаётся контроллер. Он решает какие модели взять и какие View подставить. Это срабатывает непосредственно после ввода пользователем какого-то действия и сразу же прекращает своё существование, как только ответ будет возвращён пользователю. Очень похоже на команду. Второй способ подразумевает использование активного метода, выражающегося в подписке на события. Контроллер использует шаблон, например, меню, который позволяет написать, какие методы в модели будут вызваны при нажатия пользователем определённого пункта меню.
## Простой способ - пассивный
### Создаём контроллер

```java
package рф.пинж.ios.controller;

import рф.пинж.ios.command.CommandSender;
import рф.пинж.ios.model.prototype.forum.Topic;
import рф.пинж.ios.repository.forum.TopicRepository;
import рф.пинж.ios.view.WelcomeView;

public class WelcomeController extends Controller {
    public WelcomeController() {
        super(null, new WelcomeView());
    }

    @URL("index")
    public void index(CommandSender sender, String request) {
        sender.sendView(view);
    }

    @URL("about")
    public void about(CommandSender sender, String request) {
        Topic topic = TopicRepository.getFirst();
        this.view.setModel(topic);
        sender.sendView(view);
    }
}
```

Этот способ использует потрясающую возможность языка Java - аннотации (в питоне, кстати, называются декораторами по аналогии с паттерном (или нет...)). Если хочется углубиться в тему аннотации (что не является обязательным для работы с ними), можешь посмотреть метод `Server.dispatchView` . 

Аннотация URL говорит серверу, что данный метод нужно вызвать, когда будет пользователь запросит указанный URL (мы не пишем веб-приложение, однако для простоты понимания я решил назвать интонацию именно так). Обрати внимание, если ты укажешь двум методам одинаковый URL, то сработает только 1 метод. Это может показаться некорректным поведением. Впрочем, любые предложения приветствуются. 

Итак, у нас 2 контроллера. По 1 на каждый URL. Рассмотрим первый - index. Это самый первый контроллер, который обязательно вызовется при подключении пользователя. В конструктору указано View, который отобразит пользователю приветственное сообщение. Напишем этот класс:

```Java
package рф.пинж.ios.view;

public class WelcomeView extends View{
    public WelcomeView() {
        super(null);
    }

    public String prepare() {
        return "Добро пожаловать в ИОС.\nВведите help для получения справки.";
    }
}
```
 
Метод prepare возвращает текстовое представление того, что пользователь увидит на экране. Отлично. Осталось отправить это пользователю `sender.sendView(view)` . В данном примере мы не использовали модель, не было такой необходимости. 

Рассмотрим пример с моделью - `about`. Тупой пример, поскольку он возвращает первый заголовок из ветки. Но работает это так. Обращаемся к репозиторию, запрашиваем новый экземпляр класса нужной нам модели с нужными нам данными. Передаём View данные и отправляем пользователю. Довольно простой пример - мы не обрабатывали ввод пользователя и не работали как-то с данными. Однако для получения экземпляра Topic мы обратились к репозиторию. Это такой класс, который служит для создания моделей на основе SQL запросов. Вот как это выглядит в нашем случае:

```java
package рф.пинж.ios.repository.forum;

import org.sql2o.Query;
import org.sql2o.Sql2oException;
import рф.пинж.ios.Server;
import рф.пинж.ios.model.prototype.forum.Topic;
import рф.пинж.ios.repository.Repository;
import рф.пинж.ios.utils.MainLogger;

public class TopicRepository extends ModelRepository<Topic> implements IRepository<Topic>  {

    public static Topic getFirst() {
        try {
            Query query = Server.getInstance().getDatabase().createQuery("SELECT * FROM `topics` LIMIT 1");
            return (Topic) query.executeAndFetch(Topic.class);
        } catch (Sql2oException exception) {
            MainLogger.getLogger().error(exception.getMessage());
            return null;
        }
    }

}
```

Логику работы с данными следует описывать в модели. Например, закрепить преподавателю за дисциплину нужны в модели в отдельном методе. Это могло бы выглядеть вот так:

```java

public class Subject extends Model implements IModel {

    {
        super.table = "subjects";
        super.columns = List.of("id", "name", "teacher");
    }

    private int id;
    private String name;
    private Teacher teacher;

    /**
     * Закрепить преподавателя за дисциплиной
     * @param teacher экземпляр преподавателя
     */
    public static void setSubjectTeacher(Teacher teacher) {
        this.teacher = teacher;
    }

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public Teacher getTeacher() {
        return teacher;
    }

    public void setTeacher(Teacher teacher) {
        this.teacher = teacher;
    }
}
```

В статичном блоке можно расписать название таблицы и перечислить столбцы. Это нужно для работы методов CRUD (Create, Read, Update, Delete). Они описаны в классе Model и работа с ними может выглядеть вот так:

```java
    Subject subject= new Subject ();
    subject.setName("math");
    subject.setTeacher("Popov");
    (new SubjectRepository()).save(subject);
```

