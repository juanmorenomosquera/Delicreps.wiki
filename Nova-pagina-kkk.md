/*
20 de abril de 2022
Realizado por Ricardo Casas Pérez
Introducción a java swing
*/
import javax.swing.JFrame;// Marco / cuadro
import javax.swing.JLabel;// Etiquetas
import javax.swing.JTextField;// Campos de texto
import javax.swing.JButton;// Botones
import java.awt.event.ActionListener;
import java.awt.event.ActionEvent;
import javax.swing.Icon;
import javax.swing.ImageIcon;



class Main extends JFrame implements ActionListener{// inicio de la clase principal
  JLabel la,lb,lc,lrespuesta,limagen;
  JTextField txta,txtb,txtc;
  JButton btnAceptar,btnCancelar;
  ImageIcon imagen;
  Icon icoCancel,icoOK;
  
  public Main(){//inicio del constructor
    setLayout(null);
    setTitle("Geometría... y tal");
    setSize(450,300);
    //crear instancia al constructor de la clase
    imagen = new ImageIcon("logo.png");
    icoCancel= new ImageIcon("cancelar.png");
    icoOk= new ImageIcon("triangulo rectangulo puto.png");
    limagen= new JLabel(imagen);
    la=new JLabel("Ingrese a^2:");
    lb=new JLabel("Ingrese b^2:");
    lc=new JLabel("Ingrese c^2:");
    lrespuesta=new JLabel("El triangulo es:");
    txta= new JTextField("");
    txtb= new JTextField("");
    txtc= new JTextField("");
    btnAceptar = new JButton("ok");
    btnCancelar = new JButton("X");
    // Agregar coordenadas y tamaños
    la.setBounds(0,10,200,20);
    lb.setBounds(0,30,200,20);
    lc.setBounds(0,50,200,20);
    lrespuesta.setBounds(0,70,300,20);
   
    
    txta.setBounds(110,10,200,20);
    txtb.setBounds(110,30,200,20);
    txtc.setBounds(110,50,200,20);

    btnAceptar.setBounds(140,100,75,20);
    btnCancelar.setBounds(160,130,75,20);
    // Pegar a la ventana
    add(la);
    add(lb);
    add(lc);
    add(lrespuesta);
    add(txta);
    add(txtb);
    add(txtc);
    add(btnAceptar);
    add(btnCancelar);

    btnAceptar.addActionListener(this);
    btnCancelar.addActionListener(this);
    
    setVisible(true);//
  
    
    
  }//fin del constructor
  public static void main(String[] args) {//inicio del metodo principal
    System.out.println("Hello world!");
    Main Obj=new Main();
    // Main -> Nombre de la clase
    //Obj -> copia de la clase Main
    // new -> instancia hacia el conductor
    // Main(); -> constructor de la clase Main
  
    }//fin del metodo principal
  public void setLimpiar(){
    txta.setText("");
    txtb.setText("");
    txtc.setText("");
    setTitle("Calculos");
  }
  public void setCalcular(){
    String a= txta.getText();
    String b= txtb.getText();
    //String c= txtc.getText();
    double da= Double.parseDouble(a);
    double db= Double.parseDouble(b);
    double c= Math.sqrt(Math.pow(da,2)+ Math.pow(db,2));
      txtc.setText(c+"");
    lrespuesta.setText("El triangulo es: "+c);
  }
  public void actionPerformed(ActionEvent boton){
   if(boton.getSource()==btnAceptar){// Inicio if
     setCalcular();
     
     
   }// Fin if
    if(boton.getSource()==btnCancelar){
     setLimpiar();
      
    }
  }
}// fin de la clase principal