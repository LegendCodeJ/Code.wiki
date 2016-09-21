Welcome to the Code wiki!
public static void main(String[] args) {
      
      Scanner sc=new Scanner(System.in);
     int n;
       System.out.println("Input:");
       n=sc.nextInt();
       for(int i=2;i<=n;i++)
       {
           int a=0;
            for(int j=2;j<=i;j++)
           {
                if(i%j==0)
                {
                    a=1;
                    break;
                }
            }
            if(a==0)
            {
               System.out.println(""+i);
            }           
        }
  }    
}