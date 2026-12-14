CROSS_COMPILE ?= aarch64-linux-
CC = $(CROSS_COMPILE)gcc

CFLAGS = -Wall -Wextra
LIB_CFLAGS = -fPIC $(CFLAGS)
LDFLAGS = -shared

TARGET = hello

LIB = libmessage.so
OBJ = message.o

all: $(TARGET) $(LIB)
$(TARGET): main.c $(LIB)
	$(CC) $(CFLAGS) -o $@ main.c -L. -lmessage -Wl,-rpath,'$$ORIGIN'
$(LIB): $(OBJ)
	$(CC) $(LIB_CFLAGS) $(LDFLAGS) -o $@ $(OBJ)
$(OBJ): message.c message.h
	$(CC) $(LIB_CFLAGS) -c -o $@ message.c
clean:
	rm -f $(TARGET) $(LIB) $(OBJ)
.PHONY: all clean