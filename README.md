import java.util.Map;
import java.util.HashMap;

public class TaskManager {
    Map<Integer, Task> tasks = new HashMap<>();
    int taskCount;

    class Task {
        String taskName;

        Task(String taskName) {
            if (!taskName.isEmpty())
                this.taskName = taskName;
            else
                System.out.println("Invalid Task");
        }
    }

    public void createTask(String taskName) {

        Task task = new Task(taskName);
        tasks.put(++taskCount, task);
    }

    public void removeTask(int taskId) {
        tasks.remove(taskId);
    }

    public void viewTasks() {
        int count = 1;
        for (var task : tasks.entrySet()) {
            System.out.println(count++ + ". " + task.getValue().taskName + 
            "(id=" + task.getKey() + ")");
        }
    }
}

public class Main {
    public static void main(String args[]){
        TaskManager taskManager = new TaskManager();
        taskManager.createTask("my first task 1");
        taskManager.createTask("my first task 2");
        taskManager.createTask("my first task 3");
        taskManager.createTask("my first task 4");
        taskManager.createTask("my first task 5");
        taskManager.removeTask(3);
        taskManager.viewTasks();
    }
}
