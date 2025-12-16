CXX = g++
CXXFLAGS = -std=c++11 -Wall -O2 -Wno-cpp
CRYPTOPP_INCLUDE = -I/usr/include/cryptopp
CRYPTOPP_LIB = -lcryptopp
TARGET = crypto_tool

all: $(TARGET)

$(TARGET): crypto_tool.cpp
	$(CXX) $(CXXFLAGS) $(CRYPTOPP_INCLUDE) -o $@ $< $(CRYPTOPP_LIB) -DCRYPTOPP_ENABLE_NAMESPACE

test: $(TARGET)
	@echo "=== Тестирование программы шифрования ==="
	@echo ""
	@echo "1. Создаем тестовый файл..."
	@echo "Это тестовое содержимое для шифрования." > test_file.txt
	@echo "2. Тест короткого пароля (должна быть ошибка)..."
	@./$(TARGET) -e -i test_file.txt -o test1.bin -p "12345" 2>&1 | grep -q "Ошибка" && echo "OK: Короткий пароль отклонен" || echo "ERROR: Короткий пароль не отклонен"
	@echo "3. Тест шифрования..."
	@./$(TARGET) -e -i test_file.txt -o test2.bin -p "MyPass123" 2>&1
	@echo "4. Тест дешифрования..."
	@./$(TARGET) -d -i test2.bin -o test2.dec -p "MyPass123" 2>&1
	@echo "5. Проверка содержимого..."
	@diff test_file.txt test2.dec && echo "OK: Содержимое восстановлено" || echo "ERROR: Содержимое не совпадает"
