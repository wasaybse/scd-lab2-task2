Create a class Rectangle with attributes length and width, each of which defaults to 1. Provide methods that calculate the rectangle’s perimeter and area. It has set and get methods for both length and width. The set methods should verify that length and width are each floating-point numbers larger than 0.0 and less than 20.0. Write a program to test class Rectangle.

    class Rectangle {
    private double length = 1.0;
    private double width = 1.0;

    public void setLength(double length) {
        if (length > 0.0 && length < 20.0) this.length = length;
        else System.out.println("Invalid length, must be between 0.0 and 20.0");
    }

    public void setWidth(double width) {
        if (width > 0.0 && width < 20.0) this.width = width;
        else System.out.println("Invalid width, must be between 0.0 and 20.0");
    }

    public double getLength() { return length; }
    public double getWidth() { return width; }
    public double getArea() { return length * width; }
    public double getPerimeter() { return 2 * (length + width); }
    }

    public class RectangleTest {
    public static void main(String[] args) {
        Rectangle r = new Rectangle();
        java.util.Scanner sc = new java.util.Scanner(System.in);
        System.out.print("Enter Length: ");
        r.setLength(sc.nextDouble());
        System.out.print("Enter Width: ");
        r.setWidth(sc.nextDouble());
        System.out.println("Length: " + r.getLength());
        System.out.println("Width: " + r.getWidth());
        System.out.println("Area: " + r.getArea());
        System.out.println("Perimeter: " + r.getPerimeter());
    }
}
