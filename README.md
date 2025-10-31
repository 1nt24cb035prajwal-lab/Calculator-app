# Calculator-app
The calculator app using the java code
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JTextField;
import javax.swing.JButton;
import javax.swing.JPanel;
import java.awt.event.ActionListener;
import java.awt.GridLayout;
import java.awt.event.ActionEvent;

class Calculator implements ActionListener {
    JLabel l1, l2, l3, l4, l5;
    JTextField t1, t2;
    JButton b1, b2,b3,b4,b5,b6,b7;

    Calculator() {
        JFrame jf = new JFrame("Calculator(GridLayout)");
        jf.setSize(300, 250);
        jf.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        l1 = new JLabel("Calculator on 2 Number");
        l2 = new JLabel("First Number:");
        l3 = new JLabel("Second Number:");
        l4 = new JLabel("Result");
        l5 = new JLabel("Result will appear here");

        t1 = new JTextField();
        t2 = new JTextField();

        b1 = new JButton("Addition");
        b2 = new JButton("substraction");
        b3 = new JButton("Multiplication");
        b4 = new JButton("division");
        b5 = new JButton("Remeinder");

        
        b6 = new JButton("Percentage");
        b7 = new JButton("Clear");
        JPanel panel = new JPanel();
        panel.setLayout(new GridLayout(9, 2, 5, 5));

        panel.add(l1);
        panel.add(new JLabel(""));
        panel.add(l2);
        panel.add(t1);
        panel.add(l3);
        panel.add(t2);
        panel.add(b1);
        panel.add(b2);
        panel.add(b3);
        panel.add(b4);
        panel.add(b5);
        panel.add(b6);
        panel.add(b7);
        panel.add(l4);
        panel.add(l5);

        b1.addActionListener(this);
        b2.addActionListener(this);
        b3.addActionListener(this);
        b4.addActionListener(this);
        b5.addActionListener(this);
        b6.addActionListener(this);
        b7.addActionListener(this);

       

        
        

        jf.add(panel);
        jf.setVisible(true);
    }

    public void actionPerformed(ActionEvent e) {
        double a = Double.parseDouble(t1.getText());
        double b = Double.parseDouble(t2.getText());
        double result = 0.0;

        if (e.getSource() == b1)
            result = a + b;
        else if (e.getSource() == b2)
            result = a - b;
        else if (e.getSource() == b3)
            result = a * b;
        else if (e.getSource() == b4)
            result = (b != 0) ? a / b : Double.NaN;
         else if (e.getSource() == b5)
             result = (b != 0) ? a % b : Double.NaN;
         else if (e.getSource() == b6)
              result = (b != 0) ? (a / b) * 100 : Double.NaN;
         else if (e.getSource() == b7){
               t1.setText("");
                t2.setText("");
                l5.setText("Result will appear here");
                return;
} 
                     l5.setText(String.format("Result: %.2f",result));
    }
}

public class CalculatorDemo {
    public static void main(String[] args) {
        new Calculator();
    }
}
