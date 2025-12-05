# dz13
import java.util.Objects;

public interface TicketMachineState {
    void selectTicket();
    void insertMoney(double amount);
    void dispenseTicket();
    void cancelTransaction();
    void printStatus();
}

public class TicketMachine {
    private TicketMachineState currentState;
    private double balance;
    private final double ticketPrice = 50.0;
    private int ticketsAvailable = 10;
    
    private final TicketMachineState idleState;
    private final TicketMachineState waitingForMoneyState;
    private final TicketMachineState moneyReceivedState;
    private final TicketMachineState ticketDispensedState; 
    private final TicketMachineState transactionCanceledState; 
    
    public TicketMachine() {
        this.idleState = new IdleState(this);
        this.waitingForMoneyState = new WaitingForMoneyState(this);
        this.moneyReceivedState = new MoneyReceivedState(this);
        this.ticketDispensedState = new TicketDispensedState(this);
        this.transactionCanceledState = new TransactionCanceledState(this);
        
        this.currentState = idleState;
        this.balance = 0.0;
        
        System.out.println("[Состояние: Ожидание] Автомат готов к работе.");
        printMachineInfo();
    }
    
    public void setState(TicketMachineState state) {
        if (state != null) {
            this.currentState = state;
            this.currentState.printStatus();
        }
    }
    
    public void selectTicket() {
        if (ticketsAvailable <= 0) {
            System.out.println("Билеты закончились! Операция невозможна.");
            return;
        }
        currentState.selectTicket();
    }
    
    public void insertMoney(double amount) {
        currentState.insertMoney(amount);
    }
    
    public void dispenseTicket() {
        currentState.dispenseTicket();
    }
    
    public void cancelTransaction() {
        currentState.cancelTransaction();
    }
    
    public double getBalance() {
        return balance;
    }
    
    public void setBalance(double balance) {
        this.balance = balance;
    }
    
    public double getTicketPrice() {
        return ticketPrice;
    }
    
    public int getTicketsAvailable() {
        return ticketsAvailable;
    }
    
    public void decrementTickets() {
        if (ticketsAvailable > 0) {
            ticketsAvailable--;
        }
    }
    
    public TicketMachineState getIdleState() {
        return idleState;
    }
    
    public TicketMachineState getWaitingForMoneyState() {
        return waitingForMoneyState;
    }
    
    public TicketMachineState getMoneyReceivedState() {
        return moneyReceivedState;
    }
    
    public TicketMachineState getTicketDispensedState() {
        return ticketDispensedState;
    }
    
    public TicketMachineState getTransactionCanceledState() {
        return transactionCanceledState;
    }
    
    public void printMachineInfo() {
        System.out.println("Цена билета: " + ticketPrice + " руб.");
        System.out.println("Доступно билетов: " + ticketsAvailable);
    }
}

class IdleState implements TicketMachineState {
    private final TicketMachine machine;
    
    public IdleState(TicketMachine machine) {
        this.machine = Objects.requireNonNull(machine);
    }
    
    @Override
    public void selectTicket() {
        System.out.println("Выбран билет. Цена: " + machine.getTicketPrice() + " руб.");
        machine.setState(machine.getWaitingForMoneyState());
    }
    
    @Override
    public void insertMoney(double amount) {
        System.out.println("Сначала выберите билет.");
    }
    
    @Override
    public void dispenseTicket() {
        System.out.println("Сначала выберите билет и внесите деньги.");
    }
    
    @Override
    public void cancelTransaction() {
        System.out.println("Нет активной транзакции для отмены.");
    }
    
    @Override
    public void printStatus() {
        System.out.println("--- Текущий статус ---");
        System.out.println("[Состояние: Ожидание] Ожидание выбора билета.");
        System.out.println("Текущий баланс: " + machine.getBalance() + " руб.");
    }
}

class WaitingForMoneyState implements TicketMachineState {
    private final TicketMachine machine;
    
    public WaitingForMoneyState(TicketMachine machine) {
        this.machine = Objects.requireNonNull(machine);
    }
    
    @Override
    public void selectTicket() {
        System.out.println("Билет уже выбран. Внесите деньги или отмените.");
    }
    
    @Override
    public void insertMoney(double amount) {
        if (amount <= 0) {
            System.out.println("Неверная сумма.");
            return;
        }
        
        double newBalance = machine.getBalance() + amount;
        machine.setBalance(newBalance);
        
        System.out.println("Внесено: " + amount + " руб. Текущий баланс: " + newBalance + " руб.");
        
        if (newBalance >= machine.getTicketPrice()) {
            System.out.println("Сумма собрана! Можно выдавать билет.");
            machine.setState(machine.getMoneyReceivedState());
        } else {
            System.out.println("Нужно еще: " + String.format("%.2f", (machine.getTicketPrice() - newBalance)) + " руб.");
        }
    }
    
    @Override
    public void dispenseTicket() {
        System.out.println("Недостаточно средств. Внесите полную сумму: " + machine.getTicketPrice() + " руб.");
    }
    
    @Override
    public void cancelTransaction() {
        System.out.println("Транзакция отменена. Возврат денег: " + machine.getBalance() + " руб.");
        machine.setBalance(0);
        machine.setState(machine.getTransactionCanceledState());
    }
    
    @Override
    public void printStatus() {
        System.out.println("--- Текущий статус ---");
        System.out.println("[Состояние: Ожидание денег] Ожидание внесения средств.");
        System.out.println("Необходимо: " + machine.getTicketPrice() + " руб.");
        System.out.println("Текущий баланс: " + machine.getBalance() + " руб.");
    }
}

class MoneyReceivedState implements TicketMachineState {
    private final TicketMachine machine;
    
    public MoneyReceivedState(TicketMachine machine) {
        this.machine = Objects.requireNonNull(machine);
    }
    
    @Override
    public void selectTicket() {
        System.out.println("Деньги уже внесены. Нажмите 'Выдать билет' или 'Отменить'.");
    }
    
    @Override
    public void insertMoney(double amount) {
        System.out.println("Достаточно средств. Можно выдавать билет.");
    }
    
    @Override
    public void dispenseTicket() {
        System.out.println("Выдаем билет...");
        
        double change = machine.getBalance() - machine.getTicketPrice();
        if (change > 0) {
            System.out.println("Ваша сдача: " + String.format("%.2f", change) + " руб.");
        }
        
        machine.decrementTickets();
        machine.setBalance(0);
        machine.setState(machine.getTicketDispensedState());
    }
    
    @Override
    public void cancelTransaction() {
        System.out.println("Транзакция отменена. Возврат денег: " + machine.getBalance() + " руб.");
        machine.setBalance(0);
        machine.setState(machine.getTransactionCanceledState());
    }
    
    @Override
    public void printStatus() {
        System.out.println("--- Текущий статус ---");
        System.out.println("[Состояние: Деньги получены] Готово к выдаче билета!");
    }
}

class TicketDispensedState implements TicketMachineState {
    private final TicketMachine machine;
    
    public TicketDispensedState(TicketMachine machine) {
        this.machine = Objects.requireNonNull(machine);
    }
    
    @Override
    public void selectTicket() {
        System.out.println("Транзакция завершена. Начинаем новую...");
        machine.setState(machine.getIdleState());
        machine.selectTicket();
    }
    
    @Override
    public void insertMoney(double amount) {
        System.out.println("Транзакция завершена. Начните новую, выбрав билет.");
    }
    
    @Override
    public void dispenseTicket() {
        System.out.println("Билет уже выдан. Начните новую транзакцию.");
    }
    
    @Override
    public void cancelTransaction() {
        System.out.println("Транзакция уже завершена успешно.");
    }
    
    @Override
    public void printStatus() {
        System.out.println("--- Текущий статус ---");
        System.out.println("[Состояние: Билет выдан] Транзакция успешно завершена! Доступно билетов: " + machine.getTicketsAvailable());
    }
}

class TransactionCanceledState implements TicketMachineState {
    private final TicketMachine machine;
    
    public TransactionCanceledState(TicketMachine machine) {
        this.machine = Objects.requireNonNull(machine);
    }
    
    @Override
    public void selectTicket() {
        System.out.println("Начинаем новую транзакцию...");
        machine.setState(machine.getIdleState());
        machine.selectTicket();
    }
    
    @Override
    public void insertMoney(double amount) {
        System.out.println("Транзакция отменена. Начните заново, выбрав билет.");
    }
    
    @Override
    public void dispenseTicket() {
        System.out.println("Транзакция отменена. Выдача билета невозможна.");
    }
    
    @Override
    public void cancelTransaction() {
        System.out.println("Транзакция уже отменена.");
    }
    
    @Override
    public void printStatus() {
        System.out.println("--- Текущий статус ---");
        System.out.println("[Состояние: Транзакция отменена] Необходимо начать новую транзакцию.");
    }
}

public class Main {
    public static void main(String[] args) {
        TicketMachine machine = new TicketMachine();
        
        System.out.println("\n=============================================");
        System.out.println("           ПРИМЕР ИСПОЛЬЗОВАНИЯ");
        System.out.println("=============================================");
        
        System.out.println("\n--- 1. Успешная покупка с сдачей (50 -> 60) ---");
        machine.selectTicket();
        machine.insertMoney(30);
        machine.insertMoney(30);
        machine.dispenseTicket();
        
        System.out.println("\n--- 2. Отмена транзакции (20 руб. возврат) ---");
        machine.selectTicket();
        machine.insertMoney(20);
        machine.cancelTransaction();
        
        System.out.println("\n--- 3. Покупка после отмены (Точная сумма 50) ---");
        machine.selectTicket();
        machine.insertMoney(50);
        machine.dispenseTicket();
        
        System.out.println("\n--- 4. Ошибочные действия (Начало с денег) ---");
        machine.insertMoney(10);
        machine.dispenseTicket();
        
        System.out.println("\n--- 5. Покупка последним билетом ---");
        machine.selectTicket(); 
        machine.insertMoney(50);
        machine.dispenseTicket();
        
        System.out.println("\n--- 6. Попытка покупки при отсутствии билетов ---");
        machine.selectTicket();
    }
}
