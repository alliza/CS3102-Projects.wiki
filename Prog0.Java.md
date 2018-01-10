// Programming Project 0
import java.io.File;
import java.io.*;
import java.io.FileNotFoundException;
import java.util.Scanner;
public class Prog0 { 
    
    public static void main(String[] args) throws FileNotFoundException 
    {
        Scanner input = new Scanner(new File(args[0]));
        String[] arr = new String[256];
        int i = 0;
        String temp;
        
        while(input.hasNext())
        {
            arr[i] = input.next();
            i++;
        }
        for(int n = 0; n < i - 1; n++)
        {
            for(int j = 0; j < i - 1;j++)
            {
                if( arr[j].compareTo(arr[j+1]) > 0)
                {
                    temp = arr[j];
                    arr[j] = arr[j+1];
                    arr[j+1] = temp;
                }
            }
        }
        for(int k = 0; k < i ; k++)
        {
            System.out.print(arr[k]+" ");
        }
    }
    
}
