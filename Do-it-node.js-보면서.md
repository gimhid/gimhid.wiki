<pre>
function add(a, b, callback) {
    var result = a + b;
    callback(result);

    var count = 0;
    var history = function () {
        count++;
        return count + ' : ' + a+ ' + ' + b + ' = ' + result;
    };
    return history;
}

var add_history = add (10, 10, function(result) {
    console.log('파라미터로 전달된 콜백함수 호출됨');
    console.log('더하기 (10, 10의) 결과 : %d', result);
});
                                                     
/* 파라미터가 정의된 순간, callback함수인 function(result)가 실행된다 */

console.log('결과값으로 받은 함수 실행 결과 : ' + add_history());
console.log('결과값으로 받은 함수 실행 결과 : ' + add_history());
console.log('결과값으로 받은 함수 실행 결과 : ' + add_history());
</pre>