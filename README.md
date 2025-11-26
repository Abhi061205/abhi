 import java.util.*;
class Node{
	
	int data;
	Node next = null;
	
	Node(int data){

		this.data = data;
	}

}

class SingleLinkedList{

        Node head = null;

	void addFrist(int data){
		Node newnode = new Node(data);
		if(head == null){
			head = newnode;
		}else{
			newnode.next = head;
			head = newnode;
		}
	}

	void addLast(int data){
		
		Node newnode = new Node (data);

		if(head == null){
			head = newnode;
		} else {
			Node temp = head;

			while(temp.next !=null){
				temp = temp.next;
			}
			temp.next = newnode;
		}

	}

	int countEle(){

		int count = 0 ;
		Node temp = head;

		while(temp.next != null){
			count++;
			temp = temp.next;
		}
		return count+1 ;
	}

	void addAtPos(int pos , int data ){

		if(pos <= 0 || pos > countEle()){
			System.out.println("invalid choise ");
			return;
		}

		if(pos==1){
			addFrist(data);
		}else if (pos== countEle()+1){
			addLast(data);
		}else{
			Node newnode = new Node(data);
			Node temp = head;
			while(pos-2 != 0){
				pos--;
				temp = temp.next;
			}
			newnode.next = temp.next;
			temp.next=newnode;
		}
	}

	void deleteFrist(){
		if(head == null){
			System.out.println("List is empty...");
		}else{
			head = head.next;
		}
	}

	void deleteLast(){
		if(head == null){
			System.out.println("List is empty...");
		}else{
			Node temp = head;
			while(temp.next.next != null){
				temp = temp.next;
			}
			temp.next = null;
		}
	}

	void deleteAtPos(int pos){

		if(pos<=0 || pos >countEle()){
			System.out.println("Invalid postion ....");
			return;
		}
		if(pos==1){
			deleteFrist();
		}else if(pos == countEle()){
			deleteLast();
		}else{
			Node temp = head;
			while(pos-1 == 0){
				pos--;
				temp = temp.next;
			}
			temp.next = temp.next.next;
		}
	}

	void printList(){
		if(head == null){
			System.out.println("Linkked list is empty ....");
		}else{
			Node temp = head;	
			while(temp.next != null){
			System.out.print(temp.data + "->");
				temp = temp.next;
			}
			System.out.println(temp.data);
			System.out.println();
		}
	}

	

}

class Client{

	public static void main(String[]args){

		SingleLinkedList ll = new SingleLinkedList();
		Scanner sc = new Scanner (System.in);

		boolean flag = true;
		while(flag == true){

		System.out.println("_______LINKED LIST OPERATIONS_________");
		System.out.println("1. Add Frist ");
		System.out.println("2. Add Last ");
		System.out.println("3. Add At Position ");
		System.out.println("4. Delete Frist");
		System.out.println("5. Delete Last");
		System.out.println("6. Delete At Position");
		System.out.println("7. Print List ");
		System.out.println("8. Total Elements in List ");
		System.out.println("9. Exit");

		System.out.print("Enter your choise : ");
		int ch = sc.nextInt();

		switch(ch){

			case 1:
				System.out.print("enter element : ");
				int ele = sc.nextInt();
				ll.addFrist(ele);
				ll.printList();
				break;
			
			case 2:
				System.out.print("enter element : ");
				int ele1 = sc.nextInt();
				ll.addLast(ele1);
				ll.printList();
				break;
			
			case 3:
				System.out.print("enter position : ");
				int pos = sc.nextInt();
				System.out.print("enter element : ");
				int ele2 = sc.nextInt();
				ll.addAtPos(pos,ele2);
				ll.printList();
				break;
			case 4:
				System.out.print("Frist Element Deleted ");
				ll.deleteFrist();
				ll.printList();
				break;
			
			case 5:
				System.out.print("Last Element Deleted  ");
				ll.deleteLast();
				ll.printList();
				break;
			
			case 6:
				System.out.print("enter position : ");
				int pos2 = sc.nextInt();
				System.out.print(pos2+" Element Deleted ");
				ll.deleteAtPos(pos2);
				ll.printList();
				break;
			
			case 7:
				System.out.println("****** List Data ********");
				ll.printList();
				break;
			case 8:
				System.out.println("Node Count :"+ ll.countEle());
				break;
			
			case 9:
				System.out.println("Exiting.....");
				flag = false;
		}
		}
	}

}
