# C-Project-Library-Management-System
Features
* Add Books
* Display Books
* Search Book
  Technologies
* C Language
* Structures
* Arrays
   <img width="951" height="1025" alt="Screenshot 2026-05-10 092059" src="https://github.com/user-attachments/assets/15e53f8a-521e-47d4-b482-1ce2a7cdffa3" />
     Sample code:-   printf("Enter Book Name: ");
                scanf("%s", books[n].name);

                n++;
                printf("Book Added Successfully!\n");
                break;

            case 2:
                for(int i = 0; i < n; i++) {
                    printf("%d %s\n", books[i].id, books[i].name);
                }
                break;

            case 3:
                return 0;
        }
    }
}
