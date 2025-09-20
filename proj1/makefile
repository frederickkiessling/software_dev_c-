CXX=g++

CXXFLAGS = -std=c++17 -Iinclude
LDFLAGS = -lgtest -lgtest_main -lpthread

test: compiletest
	bin/teststrutils

compiletest: obj/StringUtils.o obj/StringUtilsTest.o
	$(CXX) -o bin/teststrutils obj/StringUtils.o obj/StringUtilsTest.o $(LDFLAGS)

obj/StringUtils.o: src/StringUtils.cpp include/StringUtils.h
	$(CXX) -o obj/StringUtils.o -c $(CXXFLAGS) src/StringUtils.cpp

obj/StringUtilsTest.o: testsrc/StringUtilsTest.cpp include/StringUtils.h
	$(CXX) -o obj/StringUtilsTest.o -c $(CXXFLAGS) testsrc/StringUtilsTest.cpp

clean:
	rm -rf obj/*
	rm -rf bin/*



	
