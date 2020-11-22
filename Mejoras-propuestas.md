# Mejoras propuestas

* **Mostrar las minas:** Esta mejora se trata de que aparezcan las mians al final de la partida sea cual sea el final de esta, es decir, que si explota una de las minas, al dar en el botón de la ventana que nos dice el resulatado de la partida, nos mostrará donde se localizaban las minas en el tablero o en caso contrario si conseguimos no dar con ninguna mina, se mostrará la posición de las minas para verificar que el usuario no a "pisado" ninguna. Un fragmento del código de esta función seria el siguiente: 
<pre><code>public void esMina(int i, int j) {
		panelesJuego[i][j].remove(botonesJuego[i][j]);
		ImageIcon mina = new ImageIcon(getClass().getResource("mine.png"));
		JLabel iconoMina = new JLabel();
		iconoMina.setBorder(BorderFactory.createLineBorder(Color.BLACK, 2));
		panelesJuego[i][j].setBackground(Color.RED);
		iconoMina.setHorizontalAlignment(SwingConstants.CENTER);
		iconoMina.setIcon(mina);
		panelesJuego[i][j].add(iconoMina);
		refrescarPantalla();
	}</code></pre> 

* **Reproducir sonido:** Esta función se basa en crear un hilo que reproduce el sonido de la explosión de la mina,  que se inicia cuando el jugador encuentra una mina, dando fin a la partida. Un poco de esta función seria el siguiente código: 

<pre><code>public static void reproducirExplosion() throws JavaLayerException, InterruptedException, FileNotFoundException {
        final Player explosion = new Player(new FileInputStream("src\\Buscaminas\\explosion.mp3"));
        new Thread() {
            public void run() {
                try {
                    while (true) {
                        if (!explosion.play(1)) {
                            break;
                        }
                    }
                } catch (JavaLayerException e) {
                    e.printStackTrace();
                }
            }
        }.start();
        Thread.sleep(6000);
        explosion.close();
    }</code></pre> 