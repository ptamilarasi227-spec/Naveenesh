# Naveenesh
Movie audio launch ticket booking 
import java.util.Scanner;

class TicketBooking {
    private String eventName;
    private int totalSeats;
    private int availableSeats;
    private boolean[] seats;

    public TicketBooking(String eventName, int totalSeats) {
        this.eventName = eventName;
        this.totalSeats = totalSeats;
        this.availableSeats = totalSeats;
        this.seats = new boolean[totalSeats];
    }

    public void bookTicket(int seatNumber) {
        if (seatNumber > 0 && seatNumber <= totalSeats) {
            if (!seats[seatNumber - 1]) {
                seats[seatNumber - 1] = true;
                availableSeats--;
                System.out.println("Ticket booked successfully for seat " + seatNumber);
            } else {
                System.out.println("Seat " + seatNumber + " is already booked");
            }
        } else {
            System.out.println("Invalid seat number");
        }
    }

    public void cancelTicket(int seatNumber) {
        if (seatNumber > 0 && seatNumber <= totalSeats) {
            if (seats[seatNumber - 1]) {
                seats[seatNumber - 1] = false;
                availableSeats++;
                System.out.println("Ticket cancelled successfully for seat " + seatNumber);
            } else {
                System.out.println("Seat " + seatNumber + " is not booked");
            }
        } else {
            System.out.println("Invalid seat number");
        }
    }

    public void viewAvailableSeats() {
        System.out.println("Available seats: " + availableSeats);
        for (int i = 0; i < totalSeats; i++) {
            if (!seats[i]) {
                System.out.print((i + 1) + " ");
            }
        }
        System.out.println();
    }

    public static void main(String[] args) {
        TicketBooking ticketBooking = new TicketBooking("Movie Audio Launch", 10);
        Scanner scanner = new Scanner(System.in);

        while (true) {
            System.out.println("1. Book Ticket");
            System.out.println("2. Cancel Ticket");
            System.out.println("3. View Available Seats");
            System.out.println("4. Exit");

            System.out.print("Enter your choice: ");
            int choice = scanner.nextInt();

            switch (choice) {
                case 1:
                    System.out.print("Enter seat number: ");
                    int seatNumber = scanner.nextInt();
                    ticketBooking.bookTicket(seatNumber);
                    break;
                case 2:
                    System.out.print("Enter seat number: ");
                    seatNumber = scanner.nextInt();
                    ticketBooking.cancelTicket(seatNumber);
                    break;
                case 3:
                    ticketBooking.viewAvailableSeats();
                    break;
                case 4:
                    System.exit(0);
                    break;
                default:
                    System.out.println("Invalid choice");
            }
        }
    }
}
