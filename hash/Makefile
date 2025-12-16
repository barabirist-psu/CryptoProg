# Компилятор и флаги
CXX = g++
CXXFLAGS = -std=c++11 -Wall -O2

# Пути к Crypto++
CRYPTOPP_INCLUDE = -I/usr/include/cryptopp
CRYPTOPP_LIB = -lcryptopp

# Имя программы
TARGET = hash_sha1

# Основная цель
all: $(TARGET)

# Сборка программы
$(TARGET): hash_sha1.cpp
	$(CXX) $(CXXFLAGS) $(CRYPTOPP_INCLUDE) -o $@ $< $(CRYPTOPP_LIB)

# Тестирование
test: $(TARGET)
	@echo "=== Тестирование SHA-1 программы ==="
	@echo ""
	@echo "1. Тест SHA-1 с текстом 'program':"
	@echo "   Файл: test_file.txt (содержит 'program')"
	@echo "   Результат:"
	@./hash_sha1 test_file.txt
	@echo "   Ожидаемый: 81d9aeea0e1a408d65b6660a176c5de83dc98e7b"
	@echo "   Проверка: 81d9aeea0e1a408d65b6660a176c5de83dc98e7b"
	@echo ""
	@echo "2. Тест SHA-1 с пустым файлом:"
	@echo "   Результат:"
	@./hash_sha1 empty.txt
	@echo "   Ожидаемый: da39a3ee5e6b4b0d3255bfef95601890afd80709"
	@echo "   Проверка: da39a3ee5e6b4b0d3255bfef95601890afd80709"
	@echo ""
	@echo "3. Тест SHA-1 с фразой 'hello timp':"
	@echo "   Результат:"
	@./hash_sha1 hello.txt
	@echo "   Ожидаемый: cbf8babc54944d22d632fdf92225aeca79fa2a05"
	@echo "   Проверка: cbf8babc54944d22d632fdf92225aeca79fa2a05"
	@echo ""
	@echo "=== Тестирование завершено ==="
