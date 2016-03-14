        void deleteArticle(ArticleDto articleDto);

	List<Article> findAllArticlesByCategory(String cat);
	
	List<ArticleDto> findAll();
	
	ArticleDto findArticleById(int id);
	
	ArticleDto createNewArticle(ArticleDto newArticle);
//nouveaux services ajoutés le 09/03

        void updateArticle(ArticleDto articleDto);

        ArticleDto findArticleByName(String name);





