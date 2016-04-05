SpecialJudge判题程序示例

```c
#include <stdio.h>


int spj(FILE *input, FILE *user_output);


void close_file(FILE *f){
    if(f != NULL){
        fclose(f);
    }
}


int main(int argc, char *args[]){
    FILE *input = NULL, *user_output = NULL;
    int result;
    if(argc != 3){
        printf("Usage: spj x.in x.out\n");
        return -1;
    }
    input = fopen(args[1], "r");
    user_output = fopen(args[2], "r");
    if(input == NULL || user_output == NULL){
        printf("Failed to open output file\n");
        close_file(input);
        close_file(user_output);
        return -1;
    }

    result = spj(input, user_output);
    
    close_file(input);
    close_file(user_output);
    return result;
}

int spj(FILE *input, FILE *user_output){
    /*
      parameter: 
        - input，标程输入的文件指针
        - user_output，用户输出文件的指针
      return: 
        - 如果用户答案正确，返回0
        - 如果用户答案错误返回1
        - 如果主动捕获到自己的错误，如内存分配失败，返回-1
      请用户完成此函数.
      demo:
      int a, b;
      while(fscanf(f, "%d %d", &a, &b) != EOF){
          if(a -b != 3){
              return 1;
          }
      }
      return 0;
     */
    return NULL;
}
```