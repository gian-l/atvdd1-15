<?php
 $livro = file_get_contents("alice.txt");
  $palavras = explode(" ", $livro);
 $maior = "";
    foreach ($palavras as $palavra) {
        if (mb_strlen($palavra) > mb_strlen($maior)) {
        $maior = $palavra;
}
}
print("palavra maior: " . $maior);
