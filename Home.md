# Queue

public class Queue
 
{

	int front , rear ,elm, qSize , qArr[];
 

       Queue(int size)
 
	{

		this.qSize=size;

		this.qArr=new int[qSize];

		this.front=-1;

		this.rear=-1;

	
	}

	
	public void EnQueue(int elm)

	{

		if (front==-1)


			front=0;

		
		if(rear==(qSize-1))


			System.out.println("overflow");

		
		else

			rear=rear+1;

 
		    qArr[rear]=e;


	}

	
	public int DeQueue()

	{

		if((front==-1) || (front>rear))


			System.out.println("underflow");

		
		else 

			elm =qArr[front];


			front=front+1;

		
			return elm;

			
	}

	
	public void display()

	{

		System.out.println("The data in the Queue");


		for(int i=front; i<=rear; i++)


			System.out.println(qArr[i]);

		
	}

	
	public static void main(String args[])


	{

		Queue obj=new Queue(6);
 
		obj.EnQueue(3345);

		obj.EnQueue(3456);

		obj.EnQueue(1111);

                obj.EnQueue(6781);

		obj.EnQueue(5678);

                obj.EnQueue(7543);

		obj.display();
		
		obj.DeQueue();

		obj.DeQueue();

		obj.display();

		
	}
	
	
} 

