ASCIIDOCTOR = '$HOME/.gem/ruby/3.3.0/bin/asciidoctor'

FILES = [
    'Home.asciidoc',
    'Home-jp.asciidoc',
    'UsersGuide-jp.asciidoc',
    'ProgrammingGuide-jp.asciidoc',
    'DesignBackground-jp.asciidoc'
]


task :default => :build


task :help do
	puts "[Making Rules]"
	puts "  build : Make HTML documents"
	puts "  files : List AsciiDoc files"
	puts "  clean : Delete all HTML documents"
	puts
end


task :build  => FILES do
    FILES.each do |file|
        sh format "%s %s", ASCIIDOCTOR, file
    end
end


task :files do
    FILES.each do |file|
        puts file
    end
end


task :clean do
    sh 'rm *.html'
end

